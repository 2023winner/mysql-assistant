# MySQL Assistant

**Licence:** MIT  
**Platform:** Windows  
**IDE:** Trae IDE

---

## 📖 项目简介

MySQL 数据库管理助手 - 专门处理 MySQL 密码重置、数据库初始化和 SQL 作业执行。

当用户遇到以下情况时，必须使用此技能：
- 忘记 MySQL 密码需要重置
- 需要初始化 MySQL 数据库（创建库、表、插入数据）
- 需要执行 SQL 作业或练习题
- 在 Windows 环境下操作 MySQL 遇到权限或语法问题
- 需要验证 SQL 查询结果

此技能涵盖了从密码重置到完整 SQL 作业执行的全流程，包括 Windows 特有的注意事项。

---

## ✨ 核心功能

### 1. MySQL 密码重置（Windows 环境）

当用户忘记 MySQL 密码时，按以下步骤操作：

#### 步骤 1：停止 MySQL 进程
```powershell
# 强制停止所有 MySQL 进程
taskkill /F /IM mysqld.exe 2>$null
```

#### 步骤 2：以跳过权限验证模式启动
**重要：Windows 环境下必须使用 `--shared-memory` 参数**
```powershell
cd <mysql-bin目录>
.\mysqld --skip-grant-tables --shared-memory --console
```

**注意事项：**
- `--skip-grant-tables`：跳过权限验证
- `--shared-memory`：Windows 必需，启用共享内存连接
- `--console`：在前台运行，方便查看日志

#### 步骤 3：重置密码
**MySQL 8.0 不再支持 `PASSWORD()` 函数，直接更新用户表：**
```sql
-- 使用预计算的密码哈希（密码为 '123456'）
UPDATE mysql.user
SET authentication_string='*6BB4837EB74329105EE4568DDA7DC67ED2CA2AD9',
    password_expired='N'
WHERE User='root';

FLUSH PRIVILEGES;
```

**常用密码哈希对照表：**
- `123456` → `*6BB4837EB74329105EE4568DDA7DC67ED2CA2AD9`
- `root` → `*81F5E21E35407D884A6CD4A731AEBFB6AF209E1B`
- `password` → `*2470C0C06DEE42FD1618BB99005ADCA2EC9D1E19`

#### 步骤 4：正常重启 MySQL
```powershell
# 停止跳过权限模式的 MySQL（Ctrl+C 或关闭窗口）
# 然后正常启动
.\mysqld --console
```

#### 步骤 5：验证新密码
```powershell
.\mysql -u root -p123456 -e "SELECT '登录成功' AS status;"
```

---

### 2. 数据库初始化流程

#### 创建数据库
```sql
CREATE DATABASE IF NOT EXISTS <数据库名>;
USE <数据库名>;
```

#### 执行 SQL 脚本文件
**PowerShell 中不能使用 `<` 重定向，使用以下方式：**
```powershell
# 方法 1：使用 Get-Content 管道
Get-Content <sql文件路径> | .\mysql -u root -p<密码> -D <数据库名>

# 方法 2：使用 -e 参数直接执行（适合短 SQL）
.\mysql -u root -p<密码> -D <数据库名> -e "<SQL语句>"
```

#### 完整的初始化流程示例
```powershell
# 1. 创建数据库
.\mysql -u root -p123456 -e "CREATE DATABASE IF NOT EXISTS test_db;"

# 2. 执行建表脚本
Get-Content ..\project\作业二\create.sql | .\mysql -u root -p123456

# 3. 插入数据
Get-Content ..\project\作业二\populate.sql | .\mysql -u root -p123456

# 4. 验证表结构
.\mysql -u root -p123456 -D test_db -e "SHOW TABLES;"
```

---

### 3. SQL 作业执行与验证

#### 标准执行流程
1. **查看作业要求**：先阅读 Word 文档或作业说明
2. **准备数据库**：确保数据库和表已创建，数据已插入
3. **逐题执行**：按顺序运行每道 SQL 题目
4. **验证结果**：检查查询结果是否符合预期
5. **截图记录**：在 Navicat 或命令行中截图保存结果

#### 常用 SQL 查询模板

**连接查询（等值连接）：**
```sql
SELECT c.cust_name, o.order_num
FROM customers c, orders o
WHERE c.cust_id = o.cust_id
ORDER BY c.cust_name, o.order_num;
```

**连接查询（INNER JOIN）：**
```sql
SELECT c.cust_name, o.order_num
FROM customers c
INNER JOIN orders o ON c.cust_id = o.cust_id
ORDER BY c.cust_name, o.order_num;
```

**外连接查询：**
```sql
SELECT p.prod_name, oi.order_num
FROM products p
LEFT OUTER JOIN orderitems oi ON p.prod_id = oi.prod_id
ORDER BY p.prod_name DESC;
```

**条件查询（LIKE + OR）：**
```sql
SELECT prod_id, quantity
FROM orderitems
WHERE prod_id LIKE 'ANV%' OR quantity = 50
ORDER BY prod_id;
```

**UNION 查询：**
```sql
SELECT cust_name, cust_contact, cust_email
FROM customers
WHERE cust_state = 'MI'
UNION
SELECT cust_name, cust_contact, cust_email
FROM customers
WHERE cust_state = 'IL'
ORDER BY cust_name;
```

**创建视图：**
```sql
CREATE VIEW CustomersWithOrders AS
SELECT c.*
FROM customers c
INNER JOIN orders o ON c.cust_id = o.cust_id
GROUP BY c.cust_id;
```

---

### 4. Windows PowerShell 注意事项

#### 不支持的语法
| Bash/Linux | PowerShell 替代方案 |
|------------|---------------------|
| `&&` | `;`（分号分隔命令） |
| `< file.sql` | `Get-Content file.sql \|` |
| `> output.txt` | `\| Out-File output.txt` 或 `>` |

#### 路径处理
- 使用反斜杠 `\` 或正斜杠 `/`
- 路径中包含空格时用引号包裹
- 相对路径以当前目录为基准

#### 执行策略
如果遇到执行权限问题：
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

---

### 5. 常见问题排查

#### 问题 1：MySQL 服务无法启动
**症状：** `TCP/IP, --shared-memory, or --named-pipe should be configured on NT OS`
**解决：** 添加 `--shared-memory` 参数启动

#### 问题 2：Access denied
**症状：** `ERROR 1045 (28000): Access denied for user 'root'@'localhost'`
**解决：** 使用 `--skip-grant-tables` 模式重置密码

#### 问题 3：Unknown database
**症状：** `ERROR 1049 (42000): Unknown database 'xxx'`
**解决：** 先执行 `CREATE DATABASE` 创建数据库

#### 问题 4：SQL 语法错误
**症状：** `ERROR 1064 (42000): You have an error in your SQL syntax`
**解决：**
- MySQL 8.0 不支持 `PASSWORD()` 函数
- 检查 SQL 语句中的关键字和符号
- 确保使用正确的 MySQL 版本语法

---

## ✅ 执行检查清单

在执行任何 MySQL 操作前，确认以下事项：

- [ ] MySQL 安装路径正确（如 `E:\mysql-8.0.13-winx64`）
- [ ] 当前工作目录在 `bin` 文件夹下
- [ ] 知道 root 密码或准备重置密码
- [ ] SQL 脚本文件路径正确
- [ ] 目标数据库已创建（如需要）
- [ ] PowerShell 执行策略允许运行脚本

---

## 💡 最佳实践

1. **密码重置前**：先尝试查找可能记录的密码（my.ini、日志文件、示例代码）
2. **重置密码时**：使用强密码，并记录在安全的地方
3. **执行 SQL 作业**：
   - 先阅读完整作业要求
   - 按顺序执行：创建库 → 创建表 → 插入数据 → 执行查询
   - 每道题执行后验证结果
   - 保存结果截图
4. **Windows 环境**：始终记住使用 `--shared-memory` 参数
5. **安全注意**：不要在命令行中明文显示密码（虽然 `-p密码` 方便，但会有警告）

---

## 📝 示例：完整的作业执行流程

```powershell
# 步骤 1：进入 MySQL bin 目录
cd E:\mysql-8.0.13-winx64\bin

# 步骤 2：登录 MySQL
.\mysql -u root -p123456

# 步骤 3：创建数据库
CREATE DATABASE IF NOT EXISTS test_db;
USE test_db;

# 步骤 4：创建表（假设 SQL 文件在当前目录）
source ..\project\作业二\create.sql

# 步骤 5：插入数据
source ..\project\作业二\populate.sql

# 步骤 6：执行查询题目
-- 题目 1：等值连接
SELECT c.cust_name, o.order_num
FROM customers c, orders o
WHERE c.cust_id = o.cust_id
ORDER BY c.cust_name, o.order_num;

-- 题目 2：外连接
SELECT p.prod_name, oi.order_num
FROM products p
LEFT OUTER JOIN orderitems oi ON p.prod_id = oi.prod_id
ORDER BY p.prod_name DESC;

# ... 其他题目
```

---

## 📁 相关文件位置参考

- **MySQL 安装目录**：`E:\mysql-8.0.13-winx64`
- **bin 目录**：`E:\mysql-8.0.13-winx64\bin`
- **数据目录**：`E:\mysql-8.0.13-winx64\data`
- **配置文件**：`E:\mysql-8.0.13-winx64\my.ini`
- **错误日志**：`E:\mysql-8.0.13-winx64\data\<主机名>.err`
- **作业文件**：`E:\mysql-8.0.13-winx64\project\作业二\`

---

## 🎯 技能使用提示

当用户提到以下关键词时，立即使用此技能：
- "忘记 MySQL 密码"
- "重置 MySQL 密码"
- "SQL 作业"
- "运行 SQL 题目"
- "创建数据库表"
- "MySQL 登录失败"
- "执行 SQL 文件"
- "Navicat"（配合 SQL 作业执行）

此技能专门针对 Windows 环境下的 MySQL 8.0 版本优化，包含了大量实践经验和避坑指南。

---

## 📊 项目经验总结

### 2026-03-25 完成的任务：
1. ✅ 重置 MySQL root 密码为 123456
2. ✅ 创建 test_db 数据库
3. ✅ 执行作业二的五道 SQL 题目
4. ✅ 整理项目文件夹结构
5. ✅ 创建本地技能文件

### 作业二 SQL 题目结果：
- 题目 1：连接查询（等值连接和 INNER JOIN）
- 题目 2：外连接查询（LEFT OUTER JOIN）
- 题目 3：条件查询（LIKE + OR）
- 题目 4：SQL 语句分析（UNION 查询）
- 题目 5：创建视图（CustomersWithOrders）

所有查询均已验证通过，密码已重置为 123456，MySQL 服务运行正常。

---

## 📄 License

MIT License

Copyright (c) 2026 2023winner

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
