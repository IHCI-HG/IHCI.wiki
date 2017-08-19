# IHCI开发接口规范定义

此文档为IHCI接口开发规范，接口开发人员须按此规范进行开发。此文档正在完善中。
文档目的为规范服务器端API接口，统一API接口开发风格，减少API维护成本。便于服务器端与客户端代码重用，提高团队开发效率。

项目API管理文档采用rap在线文档管理工具

    进入方法：在 http://rapapi.org/org/team/teams.do   搜索IHCI团队
    注册之后申请进入团队

接口地址为

    http://rapapi.org/workspace/myWorkspace.do?projectId=24695#245491

# API请求规范

api请求只做两种
get 或者 post
请求格式最好是简明的
有字段传字段就行了


## API地址
 所有API请求地址统一为如下格式:

    `xxxx.xx.xx/api/module/action`


moudle 对应的是某个功能模块的名字,例如user, team 这样的具体的模块

action 为具体操作的名称

## 过滤信息

如果记录数量很多，服务器不可能都将它们返回给用户。API应该提供参数，过滤返回结果

    ?page=2&per_page=100：指定第几页，以及每页的记录数。（实践中分页是最常用到的过滤方法）

    ?simplify=name： 比如一个接口用来获取单个用户数据，但是在某个地方只需要用都用户名，而不需要请求整个用户entity，则只返回一个对象中的部分数据

    ?limit=10：指定返回记录的数量

    ?offset=10：指定返回记录的开始位置。

    ?sortby=name&order=asc：指定返回结果按照哪个属性排序，以及排序顺序。

    ?xxxId=1：指定筛选条件

# API响应数据规范

## 通用响应格式

    所有返回字段中保证data字段保证为一个对象
    如果返回数据是一个数组
    该数组应为xxxList，并且为data的一个字段

### 通用数据格式
```JavaScript
{
    "code": "value",       //响应状态码，必需。客户端应首先根据此项结果进行相应处理。
    "msg":"value",         //状态信息
    "data": {              //返回数据
        "result":{
            "xxx": {
                "xxx": "xxx"
            }
        }
    }
}
```
示例：
```JavaScript
{
"code": 200, 
    "msg":"success",
    "data": {
         "loan": [],
         "comment_total": 30,
         "user": {
                 "uid": "1000005",
                 "username": "zhang3",
                 "email": "zsf@126.com",
                          "regdate": "1434981360",
                 "groupid": "18",
                 "groups": ",19,",
                 "memberid": "8",
                 "gender": "1",
                 "userstatus": "1024",
                 "course_listen": 48,
                 "authmobile": "15210096723",
                 "realname": "张三",
                 "yz": "1",
                 "school_id": "10010",
                 "schools": "",
                 "source": "0",
                 "course_focus": 13,
                 "school_focus": "3",
                 "course_order": "4",
                 "introduce": "",
                 "wx_uid": "160",
                 "num_loan": "0",
                 "num_review": "39",
                 "rdate": "2015-06-22",
                 "bindWX": true,
                 "isPwd": true,
                 "isSchoolAdmin": true,
                 "isKZAdmin": true
              }
     }
}
```

### 分页数据格式
```JavaScript
{
    "code": 200,               //响应状态码，必需。客户端应首先根据此项结果进行相应处理。
    "msg": "获取分页数据成功",    //状态信息
    "data": {                   //返回数据
        "xxxList": [
            {
                "xxx": "xxx"
            },
            ...
        ],
        "page": {
              "page": 1,       //页数
              "pageSize": 10,  //每页记录数
              "pageCount": 1,  //总页数
              "hasNext": 0,   //是否有下一页
            }
        },
}
```


# 接口返回状态码定义

200 OK - [GET]：服务器成功返回用户请求的数据，该操作是幂等的（Idempotent）。

201 CREATED - [POST/PUT/PATCH]：用户新建或修改数据成功。

202 Accepted - [*]：表示一个请求已经进入后台排队（异步任务）

204 NO CONTENT - [DELETE]：用户删除数据成功。

400 INVALID REQUEST - [POST/PUT/PATCH]：用户发出的请求有错误，服务器没有进行新建或修改数据的操作，该操作是幂等的。

401 Unauthorized - [*]：表示用户没有权限（令牌、用户名、密码错误）。

403 Forbidden - [*] 表示用户得到授权（与401错误相对），但是访问是被禁止的。

404 NOT FOUND - [*]：用户发出的请求针对的是不存在的记录，服务器没有进行操作，该操作是幂等的。

406 Not Acceptable - [GET]：用户请求的格式不可得（比如用户请求JSON格式，但是只有XML格式）。

410 Gone -[GET]：用户请求的资源被永久删除，且不会再得到的。

422 Unprocesable entity - [POST/PUT/PATCH] 当创建一个对象时，发生一个验证错误。

500 INTERNAL SERVER ERROR - [*]：服务器发生错误，用户将无法判断发出的请求是否成功。