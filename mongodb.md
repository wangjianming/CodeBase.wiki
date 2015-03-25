启动服务    
```shell
mongd -f  xxx.conf
```
连接    
```shell
./bin/mongo localhost:12345/test
```
```shell
>user admin
>db.addUser('sa','test1234') 
>mongo  localhost:27017/mano_ci
>db.auth('sa','test1234')
>db.mano_ci.find()
>db.code_by_date.find({},{"_id":false}).sort({"time":-1})
>db.shutdownServer()
```

```shell
use #dbname#
db.#collections_name#.find({x:1})
db.#collections_name#.update({x:1},{$set:{z:99}})
```
