# 构建体系：glibc 2.17 基线、包内 lib 与 PostgreSQL 适配

> 这是“Redis 便携二进制”方法在 PostgreSQL 上的第二次落地。
> 目标相同：用 GitHub Actions 编译官方源码，产出 glibc 2.17 基线、amd64/arm64
> 双架构、目标机零依赖的 tar.gz，并发布到 GitHub Release。
>
> 基础镜像（CentOS 7 + devtoolset + OpenSSL 1.1.1w + patchelf）与 Redis 项目同构，
> 本文只记录 PostgreSQL 的差异和踩坑；通用原理见
> [redis-binary/docs/build-system.md](https://github.com/lpx0312/redis-binary/blob/master/docs/build-system.md)。

## 1. 与 Redis 方案的异同

| 维度 | Redis 7.4.1 | PostgreSQL 17.11 |
| ---- | ---- | ---- |
| 编译方式 | `make BUILD_TLS=yes OPENSSL_PREFIX=...` | `./configure ... && make && make install` |
| TLS | `BUILD_TLS=yes` | `--with-openssl` |
| 产物目录 | `bin/` + `lib/` | `bin/` + `lib/` + `share/` |
| 内置模块 | 无 | `lib/` 下的 `*.so`（pg_stat_statements 等） |
| 扩展 SQL | 无 | `share/extension/` |
| 运行用户 | 可以 root（不推荐） | **拒绝 root**，必须普通用户（如 postgres） |
| RPATH | 只给 `bin/*` 设 `$ORIGIN/../lib` | `bin/*` 设 `$ORIGIN/../lib`；`lib/*.so*` 设 `$ORIGIN`；configure 默认还有绝对 RPATH |
| 依赖面 | 极小（gcc/make/zlib/openssl） | 中等（需显式关闭 readline/ICU/lz4/zstd/NLS） |
| 测试重点 | RDB/AOF/TLS/Sentinel/benchmark | initdb/启停/SQL/扩展/备份恢复/scram/pgbench |

## 2. 源码来源

- 首选：`https://ftp.postgresql.org/pub/source/v<version>/postgresql-<version>.tar.gz`
- 兜底：GitHub `https://github.com/postgres/postgres/archive/refs/tags/REL_<version with underscores>.tar.gz`
  - 例如 `17.11` → `REL_17_11`

## 3. configure 选项

```bash
CPPFLAGS="-I${OPENSSL_PREFIX}/include" \
LDFLAGS="-L${OPENSSL_LIBDIR}" \
./configure \
    --prefix="${STAGE}" \
    --with-openssl \
    --with-zlib \
    --without-readline \
    --without-icu \
    --without-lz4 \
    --without-zstd \
    --disable-nls
```

关键点：

- `--prefix` 直接指向暂存目录，`make install` 一步到位；
- `--without-readline`：免 readline/ncurses 依赖（交互行编辑非必需）；
- `--without-icu`：CentOS 7 的 ICU 太老，**PG16+ 默认开启 ICU，必须显式关**；
- `--without-lz4` / `--without-zstd`：免可选压缩库依赖；
- `--disable-nls`：免 gettext 依赖；
- `CPPFLAGS` / `LDFLAGS`：OpenSSL 1.1.1 装在 `/usr/local/openssl-1.1`，
  PG 的 configure 探测 `-lcrypto` 时不会用 pkg-config 的链接参数，必须显式传头文件和库路径。

## 4. 安装与产物

```bash
make -j"$(nproc)"
make install
make -C contrib install     # pg_stat_statements、pgcrypto、postgres_fdw 等
```

产物结构：

```text
postgresql-17.11-linux-amd64/
├── bin/      postgres initdb pg_ctl psql pg_dump pg_dumpall pg_restore
│             pg_basebackup pgbench createdb createuser pg_isready 等
├── lib/      *.so 内置模块 + libssl.so.1.1 + libcrypto.so.1.1 + libz.so.1
└── share/    时区数据、扩展 SQL、sample 配置
```

## 5. 打包关键点

### 5.1 PG 的 RPATH 特点

PG configure 默认给二进制加了指向 `$prefix/lib` 的**绝对 RPATH**。编译后 `ldd` 会把
`libpq.so.5`、`libpgcommon.so` 等解析到暂存目录内部。

打包时要做两件事：

- 已经在包内的库跳过，避免 `cp` 自己到自己报错；
- 最终把二进制 RPATH 改为 `$ORIGIN/../lib`，让包可以解压到任意目录。

```bash
patchelf --set-rpath '$ORIGIN/../lib' "${STAGE}"/bin/*
find "${STAGE}/lib" -maxdepth 1 -name '*.so*' -exec patchelf --set-rpath '$ORIGIN' {} \;
```

### 5.2 Bug 1：libcrypto 没进包

**现象**：目标机启动报 `cannot open shared object file: libcrypto.so.1.1`。

**根因**：过滤 glibc 库的正则写的是：

```bash
grep -Ev '/lib(64)?/(ld-linux|libc|libm|libpthread|libdl|...)'
```

`libc` 没有锚定，前缀匹配到了 `libcrypto`，把 `libcrypto` 当成 glibc 的 `libc` 过滤掉了；
`libssl` 不含 `libc`，所以幸免。

**为什么 CI 没抓到**：编译容器内 `ldconfig` 能全局解析到 `/usr/local` 的 `libcrypto`，
掩盖了“库没进包”的问题。

**修复**：

```bash
grep -Ev '/lib(64)?/(ld-linux|libc|libm|libpthread|libdl|librt|libgcc_s|libstdc\+\+)\.so'
```

给库名加 `.so` 后缀锚定。

### 5.3 Bug 2：libz 传递依赖

**现象**：泄漏检查发现 `/lib64/libz.so.1` 没进包。

**根因**：

- 基础镜像的 OpenSSL 是 `zlib` 模式编译的，`libcrypto` 自身依赖 `libz`；
- 带版本号的库（`libssl.so.1.1`、`libcrypto.so.1.1`、`libz.so.1`）不被 `find -name '*.so'`
  匹配到，没有设 `$ORIGIN` RPATH；
- 运行时会去系统找 `libz`，目标机没装 zlib 就挂。

**修复**：

- 匹配模式改为 `*.so*`；
- 给 `lib/` 下所有库设 `patchelf --set-rpath '$ORIGIN'`。

### 5.4 泄漏检查（必须保留）

```bash
LEAK=$(for bin in "${STAGE}"/bin/*; do
    ldd "${bin}" | awk '/=> \// {print $3}'
done | sort -u | grep -Fv "${STAGE}" | \
    grep -Ev '/lib(64)?/(ld-linux|libc|libm|libpthread|libdl|librt|libgcc_s|libstdc\+\+)\.so' || true)

[ -n "${LEAK}" ] && { echo "未打进包内的依赖:"; echo "${LEAK}"; exit 1; }
```

注意：按 **包根目录 `STAGE`** 比对，不能按 `lib/` 子串比对。`ldd` 打印 `$ORIGIN`
解析结果时带 `bin/../` 路径段，按 `lib/` 会误报。

这道检查在 CI 阶段先于真机暴露了 libz 问题，是“包内 lib”方案的关键防线。

## 6. 容器内冒烟测试

postgres 拒绝以 root 运行，冒烟测试要先创建普通用户：

```bash
id pgtest >/dev/null 2>&1 || useradd -m pgtest
install -d -o pgtest -g pgtest -m 700 /tmp/pg-smoke
chown -R pgtest "${STAGE}"
chmod o+x /root          # 让 pgtest 能穿透 /root 访问暂存目录

su pgtest -s /bin/bash <<EOS
set -e
${STAGE}/bin/initdb -D /tmp/pg-smoke -E UTF8 --locale=C -A trust
${STAGE}/bin/pg_ctl -D /tmp/pg-smoke -l /tmp/pg-smoke/logfile -o "-k /tmp/pg-smoke" -w start
${STAGE}/bin/psql -h /tmp/pg-smoke -d postgres -c 'SELECT version();'
${STAGE}/bin/pg_ctl -D /tmp/pg-smoke -m fast stop
EOS
```

## 7. 相关脚本

- [base/Dockerfile-glib2.17](../base/Dockerfile-glib2.17)
- [build/Dockerfile](../build/Dockerfile)
- [build/pgsql-build-binary.sh](../build/pgsql-build-binary.sh)
- [build/ci-build-binary.sh](../build/ci-build-binary.sh)
- [.github/workflows/build-binary.yml](../.github/workflows/build-binary.yml)

## 8. 相关文档

- [安装部署手册](./install-guide.md)
- [手动测试手册](./manual-test-guide.md)
- [真机测试报告](./test-report.md)
- [README](../README.md)
