## Create
`group add otaku br1101 20 100 10000000 1000 -H 127.0.0.1:50200 -u test-p test`
## Remove
`group remove otaku -H 127.0.0.1:50200 -u test-p test`
## AddJoin(Admin)
`group join add Admin otaku otaku -H 127.0.0.1:50200 -u test-p test`
## AddJoin(User)
`group join add User otaku otaku -H 127.0.0.1:50200 -u test-p test`

## Get
`group get all -H 127.0.0.1:50200 -u test -p test`