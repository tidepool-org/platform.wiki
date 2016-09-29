# Naming

## ID

### Database - xxxId (eg. "userId")

### Go - xxxID (eg. "userID")

## Delete vs. Destroy

### Store (database)

#### Delete (ie. update database to mark as deleted with `deletedAt` and `deletedUserId` fields)

#### Destroy (ie. remove from database)

### API

All APIs use DELETE. (Mark as delete versus destroy is an implementation detail.)
