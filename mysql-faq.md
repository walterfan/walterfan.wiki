# FAQ

## 什么是脏读和幻读， mysql 是怎么解决的？

在数据库事务中，脏读（Dirty Read）、不可重复读（Non-Repeatable Read）和幻读（Phantom Read）是三种常见的并发问题，它们都与事务的隔离级别有关。MySQL通过不同的隔离级别来解决这些问题。

1. **脏读（Dirty Read）**：
   脏读是指在一个事务中读取到了另一个事务未提交的数据。如果另一个事务回滚，那么读取到的数据就是无效的。

2. **不可重复读（Non-Repeatable Read）**：
   不可重复读是指在一个事务中，多次读取同一数据集合时，由于另一个事务的修改，返回了不同的数据。

3. **幻读（Phantom Read）**：
   幻读是指在一个事务中，多次查询返回相同的结果集，但在查询过程中，另一个事务插入了新的行，导致原本的查询结果集发生了变化。

MySQL通过以下隔离级别来解决这些问题：

- **READ UNCOMMITTED（读未提交）**：
  这是最低的隔离级别，允许脏读。在这种隔离级别下，事务可以读取未提交的数据，因此脏读、不可重复读和幻读都是可能发生的。

- **READ COMMITTED（读已提交）**：
  在这个隔离级别下，事务只能读取到已经提交的数据，从而避免了脏读。但是，不可重复读和幻读仍然可能发生。

- **REPEATABLE READ（可重复读）**：
  这是MySQL的默认隔离级别。在这个级别下，事务在整个过程中可以多次读取到相同的数据集合，避免了不可重复读。但是，幻读仍然可能发生。需要注意的是，在MySQL的InnoDB存储引擎中，对于普通的SELECT操作，可重复读隔离级别可以防止幻读的发生，但对于使用间隙锁（Gap Locks）的情况，幻读仍然可能发生。

- **SERIALIZABLE（串行化）**：
  这是最高的隔离级别，它通过锁定涉及的所有行来避免脏读、不可重复读和幻读。在这种隔离级别下，事务是串行执行的，这会导致性能显著下降，但可以提供最强的隔离保证。

MySQL通过以下机制来解决幻读：

- **Next-Key Locks**：
  在可重复读隔离级别下，InnoDB使用Next-Key Locks来锁定记录以及记录前面的间隙，这样可以防止幻读的发生。Next-Key Locks是记录锁和间隙锁的组合。

- **Gap Locks**：
  在可重复读隔离级别下，InnoDB会在查询中使用的索引记录上加上间隙锁，以防止其他事务在间隙中插入新的行。

- **Multi-Version Concurrency Control (MVCC)**：
  InnoDB存储引擎使用MVCC来处理并发控制，它允许读取操作不受写入操作的影响，从而提高并发性能。

总的来说，MySQL通过不同的隔离级别和锁机制来解决脏读、不可重复读和幻读的问题，但是需要注意的是，提高隔离级别可能会降低并发性能。因此，在实际应用中，需要根据业务需求和性能要求来选择合适的隔离级别。

## 事务之间不是隔离的吗， 为什么幻读会读到另外一个事务的更改？间隙锁（Gap Locks）是什么？

事务隔离是数据库管理系统中用来维护事务的原子性、一致性、隔离性和持久性（ACID属性）的一种机制。事务隔离确保了事务在并发执行时不会相互干扰，但是不同的隔离级别对“不会相互干扰”的定义是不同的。在某些隔离级别下，事务可以看到其他事务的部分或全部更改，这就是为什么在某些情况下会发生幻读。

### 幻读和事务隔离

幻读发生在一个事务中，当这个事务重新执行一个之前已经执行过的查询时，发现了其他事务插入的“幻影”行。这些行在第一次查询时并不存在。幻读通常与范围查询有关，比如使用`SELECT * FROM table WHERE condition`这样的查询。

- **在READ COMMITTED隔离级别**：事务每次读取数据时都会看到最新的提交数据，这意味着如果另一个事务在第一个事务两次查询之间插入了数据，那么第一个事务在第二次查询时就会看到这些新插入的行，从而产生幻读。

- **在REPEATABLE READ隔离级别**（MySQL的默认隔离级别）：对于普通的SELECT操作，InnoDB通过多版本并发控制（MVCC）确保同一个事务中多次读取的结果集是一致的，从而避免了幻读。但是，对于插入操作，如果没有使用间隙锁，幻读仍然可能发生。

### 间隙锁（Gap Locks）

间隙锁是InnoDB存储引擎用来防止幻读的一种锁机制。在InnoDB中，有两种类型的锁：

1. **记录锁（Record Locks）**：锁定具体的一行记录。

2. **间隙锁（Gap Locks）**：锁定记录之间的“间隙”，但不包括记录本身。间隙锁用于锁定一个范围，但不包括该范围内的任何实际行。

当InnoDB执行一个范围查询并且需要防止幻读时，它会在查询的记录之前的间隙上设置间隙锁。这意味着，即使没有实际的行存在于那个间隙中，其他事务也不能在这个间隙中插入新的行，从而防止了幻读。

例如，考虑以下查询：

```sql
SELECT * FROM table WHERE id BETWEEN 10 AND 20;
```

InnoDB不仅会锁定id在10到20之间的行，还会在id小于10和大于20的位置设置间隙锁，以防止其他事务在这个范围内插入新的行。

### 总结

事务隔离确保了事务的独立性和一致性，但是在不同的隔离级别下，事务可以看到其他事务的不同程度更改。幻读是由于在范围查询中，其他事务插入了新的行导致的。间隙锁是InnoDB用来防止幻读的一种机制，它通过锁定记录之间的间隙来阻止其他事务在这些间隙中插入新的行。在REPEATABLE READ隔离级别下，InnoDB使用间隙锁来防止幻读，但是在某些情况下，比如使用某些类型的索引扫描或在没有正确使用间隙锁的情况下，幻读仍然可能发生。

## What's inner join and outer join(left join and right join)

**`employees`**  
| id | name     | dept_id |
|----|----------|---------|
| 1  | Alice    | 10      |
| 2  | Bob      | 20      |
| 3  | Charlie  | NULL    |
| 4  | David    | 30      |

**`departments`**  
| id | dept_name   |
|----|-------------|
| 10 | HR          |
| 20 | Engineering |
| 40 | Marketing   |

---

### 1. **INNER JOIN**
Returns only the rows that have **matching values** in both tables.

```sql
SELECT e.name, d.dept_name
FROM employees e
INNER JOIN departments d ON e.dept_id = d.id;
```

**Result:**
| name  | dept_name   |
|-------|-------------|
| Alice | HR          |
| Bob   | Engineering |

✅ Only `Alice` and `Bob` have a department that matches.

---

### 2. **LEFT JOIN (LEFT OUTER JOIN)**
Returns **all rows from the left table** (employees), and matched rows from the right table (departments). If no match, shows NULLs.

```sql
SELECT e.name, d.dept_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id;
```

**Result:**
| name    | dept_name   |
|---------|-------------|
| Alice   | HR          |
| Bob     | Engineering |
| Charlie | NULL        |
| David   | NULL        |

✅ All employees are shown. Missing departments show as `NULL`.

---

### 3. **RIGHT JOIN (RIGHT OUTER JOIN)**
Returns **all rows from the right table** (departments), and matched rows from the left table (employees).

```sql
SELECT e.name, d.dept_name
FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.id;
```

**Result:**
| name  | dept_name   |
|-------|-------------|
| Alice | HR          |
| Bob   | Engineering |
| NULL  | Marketing   |

✅ All departments are shown, even if no employee is in that department.

---

### 4. **FULL OUTER JOIN**
Returns **all rows when there is a match in one of the tables**. Rows without a match show `NULL` on the other side.

✅ Not supported in all databases (like MySQL), but works in PostgreSQL, SQL Server, etc.

```sql
SELECT e.name, d.dept_name
FROM employees e
FULL OUTER JOIN departments d ON e.dept_id = d.id;
```

**Result:**
| name    | dept_name   |
|---------|-------------|
| Alice   | HR          |
| Bob     | Engineering |
| Charlie | NULL        |
| David   | NULL        |
| NULL    | Marketing   |


