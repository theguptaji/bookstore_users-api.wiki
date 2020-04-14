Welcome to the bookstore_users-api wiki!
# MVC structure for a golang REST API
```
+-----------+        +--------------+
| main.go   +------->+ Controller   |
+-----------+        +------+-------+
                            |
                            v
                     +------+-------+        +----+
                     | Services     +------->+ DB |
                     +--------------+        +----+
```
# Using gogin as an http framework
# Making Utils for errors, mysqlerrors, date etc.
# Connecting mysql database via go/database/sql library