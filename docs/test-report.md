# 真机测试报告：PostgreSQL 17.11 便携二进制

> 验证对象：`postgresql-17.11-linux-amd64.tar.gz`（glibc 2.17 基线，Release `v17.11`）
> 验证目标：证明包能在 CentOS 7（编译基线本身）和麒麟 V10（更高 glibc）上
> **零依赖初始化、启动、读写、扩展、备份恢复、密码认证和压测**。
>
> 下表主机地址为 RFC 5737 文档保留地址，实际测试机已脱敏。

## 1. 验证环境

| 主机 | 系统 | glibc | 架构 | 结果 | pgbench TPS |
| ---- | ---- | ---- | ---- | ---- | ---- |
| 192.0.2.41 | CentOS 7 | 2.17 | x86_64 | ✅ ALL FULL TESTS PASSED | 3203 |
| 192.0.2.42 | CentOS 7 | 2.17 | x86_64 | ✅ ALL FULL TESTS PASSED | 4961 |
| 192.0.2.45 | 麒麟 V10 | 2.28 | x86_64 | ✅ ALL FULL TESTS PASSED | 9318 |

## 2. 测试步骤

测试脚本：[output-test/full-test.sh](../output-test/full-test.sh)，覆盖 8 步：

1. 主要二进制版本（postgres/initdb/pg_ctl/psql/pg_dump/pg_restore/pg_basebackup/pgbench 等）；
2. `ldd` 全部二进制，检查无 `not found`；
3. `initdb` 初始化 + `pg_ctl start`；
4. SQL 读写 + 重启恢复；
5. contrib 扩展加载（`pg_stat_statements`）；
6. `pg_dump` / `pg_restore` 备份恢复；
7. `scram-sha-256` 认证（正确密码通过 + 错误密码必须拒绝）；
8. `pgbench` 压测。

## 3. 测试结果

三台机器全部通过：

- 全部 `bin/` 二进制可执行；
- `ldd` 无缺库，`libssl.so.1.1` / `libcrypto.so.1.1` 解析到包内 `lib/`；
- `initdb` 成功，服务启动、停止正常；
- SQL 建表、写入、重启后数据不丢；
- `pg_stat_statements` 扩展创建成功；
- `pg_dump` 备份、删库、`pg_restore` 恢复后行数一致；
- scram 认证：正确密码可登录，错误密码被拒绝；
- pgbench 压测无报错，TPS 见上表。

## 4. 测试脚本自身的坑

| # | 现象 | 根因 | 修复 |
| ---- | ---- | ---- | ---- |
| 1 | `initdb` 报不能以 root 运行 | postgres 拒绝 root | root 调用时自动降权到 `pgtest` 普通用户 |
| 2 | 超级用户变成 `pgtest` 而不是 `postgres` | `initdb` 默认用 OS 用户名作超级用户 | `initdb -U postgres` |
| 3 | `psql` 连接用户不对 | 客户端默认用 OS 用户名 | 统一 `export PGUSER=postgres` |
| 4 | `ALTER SYSTEM` + `pg_reload_conf()` 报事务错误 | 两条 SQL 塞进同一个 `-c`，psql 包成单事务 | 拆成两条 `-c`，或先 `ALTER SYSTEM` 再单独 `SELECT pg_reload_conf()` |
| 5 | `pgbench` 压测模式报参数错误 | `-q` 只在初始化模式有效 | 压测模式去掉 `-q` |

这些都是测试脚本问题，不是包的问题。

## 5. 未覆盖项

1. **TLS/SSL 连接一次都没测**：这是最大盲区。包里 TLS 库能否在目标机完成
   `sslmode=require` 握手，目前未验证。
2. **TCP 连接没测**：所有测试都走 Unix socket（`listen_addresses=''`），
   `-h 127.0.0.1` 的 TCP 路径和 `pg_hba.conf` host 规则完全没碰。
3. **arm64 包没有真机验证**：CI 内只做了容器冒烟。
4. **物理备份/PITR 未测**：`pg_basebackup` 只跑了 `--version`；
   WAL 归档恢复、`pg_upgrade` 大版本升级未验证。
5. **locale 只有 C**：没测 `zh_CN.UTF-8` 下的排序/比较。
6. **长时间 soak 未测**：pgbench 只是浅压。

前两条建议优先补进 `full-test.sh`，各约 15 行，重跑三台机器几分钟即可闭环。

## 6. 相关文档

- [构建体系](./build-system.md)
- [安装部署手册](./install-guide.md)
- [手动测试手册](./manual-test-guide.md)
- [README](../README.md)
