## Welcome to the portdis wiki!


### How to Use


    python portdis.py -h 
    portdis.py -d <destination host> -x <destination port> -f <destination db> -o <origin host> -y <origin port> -s <origin db> -k <Key Name Pattern>

- **Destination Host** ( _-d_ ) is the Redis Instance where you want to create or replace the Keys to.
- **Destination Port** ( _-x_ ) is the Port designated for the Destination Host Redis Instance which is by default, if not given is `6379`.
- **Destination DB** ( _-f_ ) is the Redis Database # where you will save your migrated Keys which is by default `0`.
- **Origin Host** ( _-o_ ) is the Redis Instance where you will get all keys you want to migrate.
- **Origin Port** ( _-y_ ) is the Port designated for the Origin Host Redis Instace which is by default, if not given is `6379`.
- **Origin DB** ( _-s_ ) is the Redis Database # where you will retrieve the keys you want to migrate which is by default `0`.
- **Key Name Pattern** ( _-k_ ) is the Redis Key Name Pattern to match for keys you want to migrate, which is basically a wrapper for Redis `KEYS` Command


### Sample Usage 
- Case 1 :  Porting Keys from the same instance but different Databases 

        $ python portdis.py -d 127.0.0.1 -f 2 -o 127.0.0.1 -s 3 -k '*PREFIX:foo*'
        Destination Host is  127.0.0.1
        Destination Port is  6379
        Destination DB is  2
        Origin Host is  127.0.0.1
        Origin Port is  6379
        Origin DB is  3
        Key Pattern is *PREFIX:foo*
        hash	PREFIX:foo_1
        hash	PREFIX:foo_2
        Process Completed

- Case 2 :  Porting Keys different instances, ports & databases

        $ python portdis.py -d aws.elasticache.instance.com -x 6399 -f 3 -o 127.0.0.1 -y 9998 -s 3 -k '*PREFIX:foo*'
        Destination Host is  aws.elasticache.instance.com
        Destination Port is  6399
        Destination DB is  3
        Origin Host is  127.0.0.1
        Origin Port is  9998
        Origin DB is  3
        Key Pattern is *PREFIX:foo*
        hash	PREFIX:foo_1
        hash	PREFIX:foo_2
        Process Completed