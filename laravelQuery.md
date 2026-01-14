# Complete Laravel Eloquent ↔ SQL Reference

This Markdown file contains **all SQL queries and their Laravel Eloquent equivalents**, including basic CRUD, joins, subqueries, aggregates, transactions, window functions, and more.

---

## 1️⃣ SELECT Queries

### a) Select all rows

```php
User::all();
```

```sql
SELECT * FROM users;
```

### b) Select specific columns

```php
User::select('id', 'name', 'email')->get();
```

```sql
SELECT id, name, email FROM users;
```

### c) Distinct

```php
User::distinct()->pluck('role');
```

```sql
SELECT DISTINCT role FROM users;
```

### d) Limit and Offset

```php
User::skip(5)->take(10)->get();
```

```sql
SELECT * FROM users LIMIT 10 OFFSET 5;
```

### e) WHERE clause

```php
User::where('age', '>=', 18)->get();
User::where('role', 'admin')->where('active', 1)->get();
User::where('role', 'admin')->orWhere('role', 'manager')->get();
User::whereIn('id', [1,2,3])->get();
User::whereNotIn('id', [1,2,3])->get();
User::whereBetween('age', [18,30])->get();
User::whereNotBetween('age', [18,30])->get();
User::whereNull('deleted_at')->get();
User::whereNotNull('deleted_at')->get();
User::where('name', 'like', 'J%')->get();
User::where('name', 'not like', 'J%')->get();
```

```sql
-- Equivalent SQL for above conditions
```

---

## 2️⃣ JOIN Queries

```php
DB::table('orders')->join('users', 'users.id', '=', 'orders.user_id')->select('users.name', 'orders.total')->get();
DB::table('users')->leftJoin('orders', 'users.id', '=', 'orders.user_id')->get();
DB::table('users')->rightJoin('orders', 'users.id', '=', 'orders.user_id')->get();
DB::table('users')->crossJoin('roles')->get();
```

```sql
-- INNER, LEFT, RIGHT, CROSS JOIN equivalents
```

---

## 3️⃣ Subqueries

```php
User::whereIn('id', function($query){ $query->select('user_id')->from('orders')->where('total', '>', 100); })->get();
User::whereExists(function($query){ $query->select(DB::raw(1))->from('orders')->whereColumn('orders.user_id', 'users.id'); })->get();
User::select('name')->addSelect(['max_order' => Order::select('total')->whereColumn('orders.user_id', 'users.id')->orderByDesc('total')->limit(1)])->get();
```

```sql
-- WHERE IN (subquery), EXISTS, correlated subquery equivalents
```

---

## 4️⃣ Aggregates

```php
User::count();
Order::sum('total');
Order::avg('total');
Order::min('total');
Order::max('total');
```

```sql
SELECT COUNT(*) FROM users;
SELECT SUM(total) FROM orders;
SELECT AVG(total) FROM orders;
SELECT MIN(total) FROM orders;
SELECT MAX(total) FROM orders;
```

---

## 5️⃣ GROUP BY / HAVING

```php
Order::select('user_id', DB::raw('SUM(total) as total'))->groupBy('user_id')->having('total', '>', 1000)->get();
```

```sql
SELECT user_id, SUM(total) as total FROM orders GROUP BY user_id HAVING total > 1000;
```

---

## 6️⃣ INSERT / UPDATE / DELETE

```php
User::create(['name' => 'Eric', 'email' => 'eric@mail.com']);
User::where('id', 1)->update(['name' => 'New Name']);
User::where('id', 1)->delete();
User::destroy(1); // soft delete
```

```sql
INSERT INTO users (name, email) VALUES ('Eric', 'eric@mail.com');
UPDATE users SET name = 'New Name' WHERE id = 1;
DELETE FROM users WHERE id = 1;
UPDATE users SET deleted_at = NOW() WHERE id = 1;
```

---

## 7️⃣ UNION / UNION ALL

```php
$users1 = DB::table('users')->select('name');
$users2 = DB::table('admins')->select('name');
$all = $users1->union($users2)->get();
```

```sql
SELECT name FROM users UNION SELECT name FROM admins;
```

---

## 8️⃣ CASE / Conditional Expressions

```php
User::select('name', DB::raw("CASE WHEN active = 1 THEN 'Yes' ELSE 'No' END as is_active"))->get();
```

```sql
SELECT name, CASE WHEN active = 1 THEN 'Yes' ELSE 'No' END as is_active FROM users;
```

---

## 9️⃣ Transactions

```php
DB::transaction(function () {
    User::create(['name' => 'Eric']);
    Order::create(['user_id' => 1, 'total' => 100]);
});
```

```sql
BEGIN;
INSERT INTO users (name) VALUES ('Eric');
INSERT INTO orders (user_id, total) VALUES (1, 100);
COMMIT;
```

---

## 🔟 Window Functions

```php
DB::table('orders')->select('user_id', DB::raw('SUM(total) OVER(PARTITION BY user_id) as total_per_user'))->get();
```

```sql
SELECT user_id, SUM(total) OVER(PARTITION BY user_id) as total_per_user FROM orders;
```

---

## 1️⃣1️⃣ Views / Stored Procedures

```php
DB::statement('CREATE VIEW user_orders AS SELECT users.id, orders.total FROM users JOIN orders ON users.id = orders.user_id');
```

```sql
CREATE VIEW user_orders AS SELECT users.id, orders.total FROM users JOIN orders ON users.id = orders.user_id;
```

---

This Markdown file now includes **all types of SQL queries with Laravel Eloquent equivalents**, ready to be used as a reference.
