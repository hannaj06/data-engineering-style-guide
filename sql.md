

### Contents
- [SQL Style Guide](#sql-style-guide)
    - [Naming](#naming)
    - [Be Explicit](#be-explicit)
        - [Table Names](#table-names)
        - [Joins](#joins)
        - [Inserts](#inserts)
        - [Views](#views)
    - [Dates](#dates)
    - [Comments](#comments)
    - [Capitalization](#capitalization)
    - [Alignment](#alignment)
    - [Spaces](#spaces)

    

## SQL Style Guide

Almost all of the following standards are enforced via [sqlfluff](https://sqlfluff.com/). If you are making changes to a sql file, always run `poetry run sqlfluff fix <sql-file or directory>` before pushing changes to your feature branch.  



### Naming

 - Don't use double quotes when creating identifiers (tables, column names, views, etc).  When an identifier is unquoted, it is stored and resolved in uppercase. When an identifier is double-quoted, it is stored and resolved exactly as entered, including case.
 - Use descriptive names when using common table expressions.

```sql
--Yes
with eligible_users as (...)

--No
with t1 as (...)
```
- Short aliases can be helpful for fully qualified table names

```sql
rk_prod_db.public.rk_users users
```

- Use `as` when aliasing column names.

```sql
--Yes
select
    case when ... then ... end as data_source

--No
select
    case when ... then ... end data_source
```

### Be Explicit
It's preferable to choose explicit syntax whenever possible.

#### Table Names
- Use fully qualified table names.

```sql
--Yes
copy into rk_prod_db.public.test_table;

--No
copy into test_table;
```

#### Joins
- Use explicit `JOINS` instead of `WHERE`.

```sql
--Yes
from
    table1
join
    table2 on table1.id = table2.id;

--No
from
    table1, table2
where table1.id = table2.id;
```

- Use qualified column names when querying multiple tables.  This will ensure unambiguous column names even as new columns get added.

```sql
--Yes
select
    orders.order_id,
    order_items.price
from orders
join order_items...

--No
select
    order_id,
    price
from orders
join order_items...
```

#### Inserts
- Use an explicit column lists

```sql
--Yes
insert into rk_prod_db.public.users (
    email,
    name
)
values (
    'foo@bar.com',
    'foo'
);
--No
insert into rk_prod_db.public.users
values (
    'foo@bar.com',
    'foo'
);
```

#### Views
- Use explicit column lists within views. This will prevent them from breaking when new columns are added
```sql
--Yes
select name, email, id from example_table

--No
select * from example_table
```


### Dates
- Prefer intervals to `dateadd`. Intervals are available in our production databases as well as Snowflake.

 ```sql
--Yes
where
    created_at > current_timestamp - interval '3 days';

--No
where
    created_at > dateadd(day, -3, current_timestamp);
 ```

### Comments
- Prefer to use `--` instead of `//` or `/* */`

### Letter Case
- Use lower case everywhere except when the situation calls for case-sensitive naming like when parsing JSON.

```sql
--Yes
merge into rk_prod_db.public.users
using rk_prod_db.staging.users

--Yes
select event_data::"Event_ID"

--No
MERGE INTO RK_PROD_DB.PUBLIC.USERS
USING RK_PROD_DB.STAGING.USERS

--No
SELECT EVENT_DATA::"Event_ID"
```

### Indentation
 - Use indentation to make code easier to read.
 - Use 4 spaces per indentation level.
 - The closing parentheses should be on a separate line matching the indentation level of the opening parentheses.

```sql
--Yes
insert into rk_prod_db.public.users (
    email,
    first_name
)
values (
    email,
    first_name
);

--No
INSERT INTO rk_prod_db.public.users(
email,
first_name)
VALUES(
email,
first_name)

--No
insert into rk_prod_db.public.users (
email,
first_name
    )
values (
email,
first_name
    )
```


### Spaces
- Use spaces around operators such as `+`, `-`, `=`, `>`.
- Use spaces following commas separating elements on a single line, e.g. `(1, 2, 3) not (1,2,3)`.

```sql
--Yes
date > current_date - interval '3 days'

--No
date>current_date-interval '3 days'
```

### Data type decisions

- Use `boolean` data types instead of `y`, `n`, `1`, `0` to represent true/false.
- Use `varchar` rather than `string`, `varchar(256)`, `text`, etc.
