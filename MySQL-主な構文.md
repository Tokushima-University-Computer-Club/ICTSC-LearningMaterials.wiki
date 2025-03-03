## 1. **データベース操作**

### データベースの作成

```sql
CREATE DATABASE test_db;

```

### データベースの削除

```sql
DROP DATABASE test_db;

```

### データベースの使用

```sql
USE test_db;

```

---

## 2. **テーブル操作**

### テーブルの作成

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

```

### テーブルの削除

```sql
DROP TABLE users;

```

### テーブルの構造確認

```sql
DESCRIBE users;

```

---

## 3. **データ操作 (CRUD: Create, Read, Update, Delete)**

### データの挿入

```sql
INSERT INTO users (name, email)
VALUES ('Ryosuke', 'ryosuke@example.com');

```

### データの取得 (SELECT)

```sql
SELECT * FROM users;

```

- 条件付きでデータ取得

```sql
SELECT name, email
FROM users
WHERE id = 1;

```

### データの更新

```sql
UPDATE users
SET email = 'new_email@example.com'
WHERE id = 1;

```

### データの削除

```sql
DELETE FROM users
WHERE id = 1;

```

---

## 4. **条件や絞り込み**

### 条件演算子

- 等しい: `=`
- 大きい/小さい: `<`, `>`
- 範囲: `BETWEEN`
- 値の集合: `IN`
- 部分一致: `LIKE`

例:

```sql
SELECT *
FROM users
WHERE name LIKE 'R%'; -- Rで始まる名前

```

---

## 5. **集計関数とグループ化**

### 集計関数

- 件数: `COUNT`
- 合計: `SUM`
- 平均: `AVG`
- 最大/最小: `MAX`, `MIN`

例:

```sql
SELECT COUNT(*) AS total_users
FROM users;

```

### グループ化

```sql
SELECT DATE(created_at) AS signup_date, COUNT(*) AS users_per_day
FROM users
GROUP BY DATE(created_at);

```

---

## 6. **JOIN（テーブル結合）**

### 内部結合（INNER JOIN）

```sql
SELECT orders.id, users.name, orders.total
FROM orders
INNER JOIN users ON orders.user_id = users.id;

```

### 外部結合（LEFT JOIN）

```sql
SELECT users.name, orders.total
FROM users
LEFT JOIN orders ON users.id = orders.user_id;

```

---

## 7. **インデックスの操作**

### インデックスの作成

```sql
CREATE INDEX idx_email ON users(email);

```

### インデックスの削除

```sql
DROP INDEX idx_email ON users;

```

---

## 8. **トランザクション**

### トランザクションの開始、コミット、ロールバック

```sql
START TRANSACTION;

UPDATE users SET email = 'rollback@example.com' WHERE id = 2;

ROLLBACK; -- 変更を元に戻す

-- または
COMMIT; -- 変更を確定

```

---

## 9. **ユーザーと権限管理**

### ユーザー作成

```sql
CREATE USER 'ryosuke'@'localhost' IDENTIFIED BY 'password123';

```

### 権限付与

```sql
GRANT ALL PRIVILEGES ON test_db.* TO 'ryosuke'@'localhost';

```

### 権限確認

```sql
SHOW GRANTS FOR 'ryosuke'@'localhost';

```