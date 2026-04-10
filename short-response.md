# Short Response: JOIN Queries and Connecting to Postgres

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is the difference between `INNER JOIN` and `LEFT JOIN`? Give a concrete example of when you would use each.

**Your answer:**

- `INNER JOIN` will include rows that match the value on the join condition, and exclude any rows that have no match on either side. An example of when to use `INNER JOIN` is for excluding empty data, such as wanting to see which users have posts, and excluding users who have no posts.
- `LEFT JOIN` will include all rows from the left table, and any rows that have no match on the right table will be included with `NULL` in the right-side columns. An example of when to use `LEFT JOIN` is for including users with no posts, in a table that shows how many posts each user has.

---

## Question 2

Look at this query. What will it return, and why do users with zero bookmarks still appear in the results?

```sql
SELECT users.username, COUNT(bookmarks.bookmark_id) AS total_bookmarks
FROM users
LEFT JOIN bookmarks ON users.user_id = bookmarks.user_id
GROUP BY users.user_id;
```

**Your answer:**

- This query will return each user's **username** and their **total bookmarks**.
- Users with zero bookmarks will still appear in the results as `LEFT JOIN` will return all the rows in the left table (`users`), so users that are not referenced in the right table will be given a value of 0.

---

## Question 3

What is the `pg` library and why can't you write SQL directly in a `.js` file without it? And what is a connection pool?

**Your answer:**

- The `pg` library allows JavaScript code to be able to communicate with a Postgres database.
- A Postgres database runs independently as a process, prohibiting Node from being able to send requests to the process. The `pg` library acts as a bridge between Node and Postgres, and creates a connection that sends SQL strings over that connection and sends back JavaScript objects.
- A **connection pool** describes the cache of database connections that are kept open and reused in queries, allowing for **less resource usage** than opening and closing connections.

---

## Question 4

What is a parameterized query and what problem does it solve? Rewrite the unsafe query below as a safe parameterized query using `pg`:

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**

- A **parameterized query** is when user-inputted values are passed separately from the SQL string, preventing a malicious user from injecting SQL queries into their input that can run unwanted SQL statements on a database.
- To fix the code above and prevent SQL injection, we can use `$NUM` placeholders that will treat user-supplied values as data only. This is shown below:

```js
// Safe!
pool.query(`SELECT * FROM users WHERE username = $1`, [username]);
```

---
