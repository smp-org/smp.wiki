### 2020/01/28
`Id` column in the `Messages` database table is of type `Long` to make indexing of the messages more performant.

### 2020/02/18
Since the `VARCHAR(MAX)` type in the database allows for storing _a lot_ of characters, constraints have been set for certain fields. The following table lists the field in a `Table.Column` format. The constraints have been applied using `DataAnnotations` on the fields in the request models placed in `Models/Requests`.

| Field                      | DB max length  | API max length |
| -------------------------- | -------------- | -------------- |
| Posts.Content              | `VARCHAR(MAX)` | 10000          |
| Users.FullName             | `VARCHAR(255)` | 255            |
| Users.Password<sup>1</sup> | `VARCHAR(255)` | 255            |
| Users.Email                | `VARCHAR(255)` | 255            |

<sup>1</sup> The C# `BCrypt` library used for hasing the password in the `CryptographyService` always returns values of the same length, regardless of the password's length. In fact, the API can support 1000+ characters long passwords.