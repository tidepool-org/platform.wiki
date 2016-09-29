# Naming

## ID

### Database

Use the form `xxxId`. For example, `userId`.

### Go

Use the form `xxxID`. For example, `userID`.

### JSON

Use the form `xxxId`. For example, `userId`.

## Delete vs. Destroy

### Store (database)

#### Delete

Update database to mark as deleted using `deletedAt` and `deletedUserId` fields. If `deletedAt` is present, then the object is considered deleted. 

The `deletedUserId` is present only if the object was deleted through the direct actions of a specific user. (Secondary deletions caused by the direct action of the user should still have the `deletedUserId` field specified.) 

If it was delete action was indirectly invoked by a command-line tool on the server then the `deletedUserId` is not set.

#### Destroy

Actually remove from the database.

### API

All APIs use the HTTP DELETE method. Whether the object in the database is marked as deleted or actually deleted from the database is an implementation detail depending upon the business rules concerning the object.
