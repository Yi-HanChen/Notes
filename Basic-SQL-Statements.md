# MS SQL Server Notes

## Contents

- [DDL（資料定義語言）](#ddl-data-definition-language)
- [DML（資料操作語言）](#dml-data-manipulation-language)
- [DCL（資料控制語言）](#dcl-data-control-language)
- [DQL（資料查詢語言）](#dql-data-query-language)

---

## DDL (Data Definition Language)
- [CREATE](#CREATE新增)
- [ALTER](#ALTER修改)
- [DROP](#DROP刪除)

### CREATE（新增）

建立資料庫或資料庫物件

```sql
-- 建立資料庫
CREATE DATABASE DatabaseName;

-- 建立資料表
CREATE TABLE TableName (
    Column1 INT,
    Column2 VARCHAR(50)
);
```


### ALTER（修改）

修改既有資料庫物件的結構

```sql
-- 新增欄位
ALTER TABLE TableName
ADD ColumnName INT;

-- 修改欄位資料型態
ALTER TABLE TableName
ALTER COLUMN ColumnName VARCHAR(100);

-- 刪除欄位
ALTER TABLE TableName
DROP COLUMN ColumnName;
```


### DROP（刪除）

刪除資料庫或資料庫物件，包含其結構及所包含的資料

```sql
-- 刪除資料庫
DROP DATABASE DatabaseName;

-- 刪除資料表
DROP TABLE TableName;
```


## Notes

- `CREATE`：建立資料庫物件
- `ALTER`：修改資料庫物件結構
- `DROP`：刪除資料庫物件及其結構
- `DROP TABLE` 與 `DELETE`：前者會刪除整個資料表，後者只刪除資料紀錄

---

## DML (Data Manipulation Language)

- [INSERT](#INSERT新增)
- [UPDATE](#UPDATE修改)
- [DELETE](#DELETE刪除)
- [SELECT](#SELECT查詢)
- [MERGE](#MERGE合併)


### INSERT（新增）

新增資料紀錄至資料表

```sql
-- 新增單筆資料
INSERT INTO TableName (Column1, Column2)
VALUES (Value1, Value2);

-- 新增多筆資料
INSERT INTO TableName (Column1, Column2)
VALUES
    (Value1, Value2),
    (Value3, Value4);
```


### UPDATE（更新）

修改資料表中既有的資料紀錄

```sql
UPDATE TableName
SET Column1 = Value1
WHERE Condition;
```


### DELETE（刪除）

刪除資料表中的資料紀錄

```sql
-- 刪除指定資料
DELETE FROM TableName
WHERE Condition;

-- 刪除所有資料
DELETE FROM TableName;
```


### SELECT（查詢）

查詢資料表中的資料

```sql
-- 查詢所有欄位
SELECT *
FROM TableName;

-- 查詢指定欄位
SELECT Column1, Column2
FROM TableName;

-- 條件查詢
SELECT *
FROM TableName
WHERE Condition;
```
Note: SELECT的詳細語法將在DML部分詳細說明


### MERGE（合併）

比對來源資料（Source）與目標資料（Target），依比對結果執行新增、更新或刪除

```sql
MERGE INTO TargetTable AS T
USING SourceTable AS S
ON T.ID = S.ID

WHEN MATCHED THEN
    UPDATE SET T.Name = S.Name

WHEN NOT MATCHED BY TARGET THEN
    INSERT (ID, Name)
    VALUES (S.ID, S.Name);
```

---

## DCL (Data Control Language)

- [GRANT](#grant授予權限)
- [REVOKE](#revoke撤銷權限)
- [DENY](#deny拒絕權限)


### GRANT（授予權限）

授予使用者或資料庫主體特定權限

```sql
-- 授予查詢權限
GRANT SELECT
ON OBJECT::TableName
TO UserName;

-- 授予多種權限
GRANT SELECT, INSERT, UPDATE
ON OBJECT::TableName
TO UserName;
```


### REVOKE（撤銷權限）

撤銷先前透過 `GRANT` 或 `DENY` 設定的權限

```sql
-- 撤銷查詢權限
REVOKE SELECT
ON OBJECT::TableName
FROM UserName;
```


### DENY（拒絕權限）

明確拒絕使用者或資料庫主體的特定權限

```sql
-- 拒絕查詢權限
DENY SELECT
ON OBJECT::TableName
TO UserName;
```


## Notes（注意事項）

- `GRANT`：授予權限
- `REVOKE`：撤銷權限設定，不等同於明確拒絕權限
- `DENY`：明確拒絕權限，通常優先於透過其他方式取得的 `GRANT` 權限
- 權限可套用於不同層級的安全性物件，例如資料庫、資料表及資料庫結構描述（Schema）
- `GRANT`、`REVOKE`、`DENY` 的適用主體與權限範圍，依 SQL Server 的安全性設定而定

---

## DQL (Data Query Language)
- [SELECT](#SELECT)
- JOIN
    - [INNER JOIN](#1-inner-join內部連接)
    - [LEFT JOIN](#2-left-join左外部連接)
    - [RIGHT JOIN](#3-right-join右外部連接)
    - [FULL OUTER JOIN](#4-full-outer-join)
    - [CROSS JOIN](#5-cross-join)
    - [SELF JOIN](#6-self-join)
    - [JOIN 類型總整理](#join-類型總整理)

### SELECT

```sql
-- 書寫順序
SELECT [DISTINCT] Column1, Column2, ...
FROM TableName
[JOIN AnotherTable ON JoinCondition]
[WHERE Condition]
[GROUP BY Column1, Column2, ...]
[HAVING GroupCondition]
[ORDER BY Column1 [ASC | DESC]];
```

<br>
邏輯處理順序

```sql
-- 邏輯處理順序（簡化）
FROM
JOIN / ON
WHERE
GROUP BY
HAVING
SELECT
DISTINCT
ORDER BY
TOP;
```

Note: 
- 在 SELECT 子句中建立的欄位別名只能在 ORDER BY 子句中使用
- 在 SQL Server 中，DISTINCT 會將 NULL 視為重複

---

### JOIN

## 範例資料表

**Employees（員工表）**

| EmployeeID | Name | DepartmentID |
|---:|---|---:|
| 1 | Alice | 10 |
| 2 | Bob | 20 |
| 3 | Charlie | 30 |
| 4 | David | NULL |

**Departments（部門表）**

| DepartmentID | DepartmentName |
|---:|---|
| 10 | HR |
| 20 | IT |
| 40 | Finance |

兩張資料表透過 `DepartmentID` 建立關聯。

---

## 1. INNER JOIN（內部連接）

只回傳兩張資料表中符合連接條件的資料。

```sql
SELECT *
FROM Employees AS E
INNER JOIN Departments AS D
    ON E.DepartmentID = D.DepartmentID;
```

**查詢結果**

| EmployeeID | Name | DepartmentID | DepartmentName |
|---:|---|---:|---|
| 1 | Alice | 10 | HR |
| 2 | Bob | 20 | IT |

---

## 2. LEFT JOIN（左外部連接）

回傳左側資料表的所有資料，以及右側資料表中符合條件的資料。

若右側沒有符合的資料，欄位以 `NULL` 表示。

```sql
SELECT *
FROM Employees AS E
LEFT JOIN Departments AS D
    ON E.DepartmentID = D.DepartmentID;
```

**查詢結果**

| EmployeeID | Name | DepartmentID | DepartmentName |
|---:|---|---:|---|
| 1 | Alice | 10 | HR |
| 2 | Bob | 20 | IT |
| 3 | Charlie | 30 | NULL |
| 4 | David | NULL | NULL |

---

## 3. RIGHT JOIN（右外部連接）

回傳右側資料表的所有資料，以及左側資料表中符合條件的資料。

若左側沒有符合的資料，欄位以 `NULL` 表示。

```sql
SELECT *
FROM Employees AS E
RIGHT JOIN Departments AS D
    ON E.DepartmentID = D.DepartmentID;
```

**查詢結果**

| EmployeeID | Name | DepartmentID | DepartmentName |
|---:|---|---:|---|
| 1 | Alice | 10 | HR |
| 2 | Bob | 20 | IT |
| NULL | NULL | 40 | Finance |

---

## 4. FULL OUTER JOIN（完整外部連接）

回傳左右兩張資料表的所有資料。

- 符合條件的資料會合併。
- 左側沒有對應資料，左側欄位保留原值，右側欄位為 `NULL`。
- 右側沒有對應資料，右側欄位保留原值，左側欄位為 `NULL`。

```sql
SELECT *
FROM Employees AS E
FULL OUTER JOIN Departments AS D
    ON E.DepartmentID = D.DepartmentID;
```

**查詢結果**

| EmployeeID | Name | DepartmentID | DepartmentName |
|---:|---|---:|---|
| 1 | Alice | 10 | HR |
| 2 | Bob | 20 | IT |
| 3 | Charlie | 30 | NULL |
| 4 | David | NULL | NULL |
| NULL | NULL | 40 | Finance |

---

## 5. CROSS JOIN（交叉連接）

將左側資料表的每一筆資料，與右側資料表的每一筆資料進行組合，產生笛卡兒積（Cartesian Product）。

不需要使用 `ON` 指定連接條件。

```sql
SELECT *
FROM Employees AS E
CROSS JOIN Departments AS D;
```

**查詢結果（部分）**

| Employee | Department |
|---|---|
| Alice | HR |
| Alice | IT |
| Alice | Finance |
| Bob | HR |
| Bob | IT |
| Bob | Finance |
| Charlie | HR |
| ... | ... |

本例有 4 筆員工資料及 3 筆部門資料，因此結果筆數為：

`4 × 3 = 12`

---

## 6. SELF JOIN（自我連接）

將同一張資料表與自己進行 JOIN，常用於處理資料表內部的關聯，例如員工與主管的關係。

假設 Employees 表新增 `ManagerID` 欄位：

| EmployeeID | Name | ManagerID |
|---:|---|---:|
| 1 | Alice | NULL |
| 2 | Bob | 1 |
| 3 | Charlie | 1 |
| 4 | David | 2 |

**查詢員工及其主管**

```sql
SELECT
    E.Name AS Employee,
    M.Name AS Manager
FROM Employees AS E
LEFT JOIN Employees AS M
    ON E.ManagerID = M.EmployeeID;
```

**查詢結果**

| Employee | Manager |
|---|---|
| Alice | NULL |
| Bob | Alice |
| Charlie | Alice |
| David | Bob |

使用不同別名 `E` 和 `M`，分別代表員工與主管。

---

## JOIN 類型總整理

| JOIN 類型 | 回傳資料 |
|---|---|
| `INNER JOIN` | 兩表符合條件的資料 |
| `LEFT JOIN` | 左表全部資料及右表符合的資料 |
| `RIGHT JOIN` | 右表全部資料及左表符合的資料 |
| `FULL OUTER JOIN` | 兩表全部資料 |
| `CROSS JOIN` | 兩表所有可能的組合 |
| `SELF JOIN` | 同一張表與自己連接 |

---

## Notes（注意事項）

- `JOIN` 單獨使用時，通常等同於 `INNER JOIN`。
- `LEFT JOIN`、`RIGHT JOIN`、`FULL OUTER JOIN` 屬於外部連接（Outer Join）。
- `SELF JOIN` 並非獨立的 JOIN 關鍵字，而是一種使用 JOIN 的方式。
- `LEFT JOIN` 與 `RIGHT JOIN` 可以透過交換左右資料表改寫，實務上常使用 `LEFT JOIN`。
- `CROSS JOIN` 不需要 `ON` 條件，結果筆數為兩表筆數相乘。
