# Query API

The Query API allows developers to retrieve data in declarative manner that works with other parts of the system like actions and policies using a SQL-like terminology.

## Basic Syntax

A query is composed of selectors, filters, sorting, and pagination parameters. Here is a simple example of a query:

```ts
query(
  select('id'),
  select('name'),
  where('status', 'equals', 'active'),
  sort('createdAt', 'asc'),
);
```

### Components

#### `query`

Instantiates a query object.

```ts
query(
  select('column1'),
  sort('column1', 'asc'),
  or(...conditions, and(...conditions), and(...conditions)),
);
```

#### `and`

Groups multiple conditions with an AND operator.

```ts
and(...conditions: Condition[]);
```

Example:

```ts
query(and(where('column1', 'equals', 1), where('column2', 'equals', 2)));
```

#### `or`

Groups multiple conditions with an OR operator.

```ts
or(...conditions: Condition[]);
```

Example:

```ts
query(or(where('column1', 'equals', 1), where('column2', 'equals', 2)));
```

#### `where`

Creates a condition

```ts
where(column: string, operator: Operator, value: Value);
```

Operators:

- `equals`
- `not_equals`
- `is`
- `is_not_empty`
- `is_empty`
- `like`
- `ends_with`
- `starts_with`
- `contains`
- `more_than`
- `less_than`
- `more_than_or_equals`
- `less_than_or_equals`
- `one_of`
- `not_one_of`

#### `select`

Selects a column to be returned.

```ts
select(column: string);
```

Example: selecting multiple columns

```ts
query(select('column1'), select('column2'));
```

#### `sort`

Sorts the result by a column.

```ts
sort(column: string, direction: 'asc' | 'desc');
```

Example:

```ts
query(sort('column1', 'asc'), sort('column2', 'desc'));
```

### Examples

#### Retrieve All Open Tickets

```ts
query(where('status', 'equals', 'open'));
```

#### Retrieve All Tickets Assigned to a Specific User

```ts
query(where('assignee', 'equals', '@trigger:body.assignee'));
```

<small>_In this example, we are retrieving all tickets assigned to a specific user. The `assignee` column is compared to the `assignee` value from the request body;_</small>

#### Retrieve All Opened Tickets Assigned to a Specific User and Created After a Specific Date

```ts
query(
  where('assignee', 'equals', '@trigger:body.assignee'),
  where('status', 'equals', 'open'),
  where('createdAt', '>=', '@trigger:body.date'),
);
```

#### Retrieve All Tickets Created This Month

```ts
query(where('createdAt', 'after', date.after.startOfThisMonth()));
```

#### Retrieve Tickets that have the word "urgent" in the title

```ts
query(where('title', 'contains', 'urgent'));
```

<small>_In this example, we are retrieving all tickets created after the last month;_</small>

### Reference

#### `after`

Creates a date operation to filter records after a prdefined dates.

- Week
- Month
- Year

##### Week

Example: Get all records created this week.

```ts
query(where('createdAt', 'after', date.after.startOfThisWeek()));
```

Example: Get all records created last week.

```ts
query(where('createdAt', 'after', date.after.weekAgo()));
```

Example: Get all records created 3 weeks ago.

```ts
query(where('createdAt', 'after', date.after.weeksAgo(3)));
```

##### Month

Example: Get all records created this month.

```ts
query(where('createdAt', 'after', date.after.startOfThisMonth()));
```

Example: Get all records created last month.

```ts
query(where('createdAt', 'after', date.after.monthAgo()));
```

Example: Get all records created 3 months ago.

```ts
query(where('createdAt', 'after', date.after.monthsAgo(3)));
```

##### Year

Example: Get all records created this year.

```ts
query(where('createdAt', 'after', date.after.startOfThisYear()));
```

Example: Get all records created last year.

```ts
query(where('createdAt', 'after', date.after.yearAgo()));
```

Example: Get all records created 3 years ago.

```ts
query(where('createdAt', 'after', date.after.yearsAgo(3)));
```

### SQL to QueryAPI

In SQL, you can write a query like this:

```sql
SELECT * FROM users WHERE id = 1;
```

Which you can write the same query like this:

```ts
query(where('id', 'equals', 1));
```

Another example, in SQL you can write a query like this:

_We don't specify the table name in the query function, rather in the action that uses the query._

```sql
SELECT * FROM users WHERE id = 1 AND name = 'Alice';
```

You can write the same query like this:

```ts
query(where('id', 'equals', 1), where('name', 'equals', 'Alice'));
```

Or you can write it with `and` function if you want to explicitly show that you are combining multiple conditions:

```ts
query(and(where('id', 'equals', 1), where('name', 'equals', 'Alice')));
```
