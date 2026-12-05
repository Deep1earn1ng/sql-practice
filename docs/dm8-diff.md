# 达梦 DM8 与 MySQL 语法差异

| 项 | MySQL | 达梦 DM8 |
|---|---|---|
| 自增列 | `AUTO_INCREMENT` | `IDENTITY(1,1)` |
| 分页 | `LIMIT offset, size` | 支持 `LIMIT`，标准写法用 `ROWNUM` |
| 字符串拼接 | `CONCAT(a,b)` | `a \|\| b` 或 `CONCAT` |
| 当前时间 | `NOW()` | `SYSDATE` / `CURRENT_TIMESTAMP` |
| 空值处理 | `IFNULL` | `COALESCE` / `NVL` |
| 大小写 | 默认不敏感 | 默认敏感，建库时可配 |
| 自增获取 | `LAST_INSERT_ID()` | `SELECT @@IDENTITY` 或序列 |

## 测试时容易踩的坑

1. 建表语句直接复制 MySQL 的会报错，`AUTO_INCREMENT` 要改
2. 字段名大小写不一致会报“无效的列名”
3. 分页 SQL 在两种库上结果可能不同，需分别验证
