### 2020/01/28
`Id` column in the `Messages` database table is of type `Long` to make indexing of the messages more performant.

### 2020/02/18
Since the `VARCHAR(MAX)` type in the database allows for storing _a lot_ of characters, constraints have been set for certain fields. The following table lists the field in a `Table.Column` format. The constraints have been applied using `DataAnnotations` on the fields in the request models placed in `Models/Requests`.

| Field          | Max length |
| -------------- | ---------- |
| Posts.Content  | 10000      |
| Users.FullName | 256        |
| Users.Password | 256        |