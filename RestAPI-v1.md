RestAPI  
基本的にTokenデータはBearerに書きます。  


## Token
||URI|内容|
|---|---|---|
|POST|api/v1/token|Generate Token|
|GET|api/v1/token|Token Check|
|DELETE|api/v1/token|Token Delete|

### GenerateToken
`{"user": "test","pass": "test"}`

## VM
||URI|内容|
|---|---|---|
|PUT|api/v1/vm|VM作成|