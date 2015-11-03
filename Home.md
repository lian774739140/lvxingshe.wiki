#说明
url:{必选参数}，[可选参数]  
GET 不存在页面返回  
`{status:-404}`  
POST 不存在页面返回  
http413  
非法输入一律返回
`{status:-4}`  


# 登入注册

***

### 获取短信验证码 GET /phone_code/{phone_number}
成功返回  
`{status:1}`  
获取失败返回  
`{status:-1}`  
被一小时内禁止获取验证码的手机号返回  
`{status:-2}`  
四位短信验证码过期时间：5分钟  

***

### 手机号注册 POST /phone/{phone_number}/{code}/{md5(password)}/{status}
status=1表示摄影师，2表示用户  
post参数见下表，可选0到多个  
* userName:姓名
* userSex:性别，值只能为‘男’或‘女’
* headPhoto:上传大小不超过2M，格式为png/jpeg/jpg，服务器一旦捕获非法上传将返回http413，断开连接，并锁定用户rank为-30  
* userCity:六位城市码，如010101
* userDescription:个人描述，400字（中文）以内  

成功返回  
`{status:1,token:"6b969524a0b9cdac19ea35074bc634e9",userId:0，easemob:'6b969524a0b9cdac19ea35074bc634e9'}`  
验证码失败返回  
`{status:-1}`  
手机号码已使用  
`{status:-2}`  
token存入cookie中，默认有效期3个月  
同一号码连续验证码失败3次一小时内

***

### 用户登入 GET /login/{account}/{md5(password)}/[code]
成功返回  
```
{
  status:1,
  token:"6b969524a0b9cdac19ea35074bc634e9",
  userId:0，
  easemob:'6b969524a0b9cdac19ea35074bc634e9',
  userDatas:{
              userName:'中铭'，
              userSex:'男',
              headPhoto:'upload_054b75944d5e689d39f4cba393812993.png',
              userCity:'100100',
              status:1
            }
}
```  
账户或密码错误返回  
`{status:-1}`  
code验证码错误返回  
`{status:-2}`  
登入成功但该用户并未完成信息填写  
`{status:3,token:"6b969524a0b9cdac19ea35074bc634e9",userId:0，easemob:'6b969524a0b9cdac19ea35074bc634e9'}`

##### 将获取的token保存在cookie中
##### 注意，在需要token的GET请求中，无token或错误的token将一律返回  
`{status:-10}`  
在需要token的请求中，因用户被锁定将返回  
`{status:-11,rank:-30}`  
帐号级别  
* ————————3:注册并通过（短信或邮箱）验证且填完必填信息的用户（正常用户）
* ————————2:注册并通过（短信或邮箱）验证但未填完必填信息的用户
* ————————1:注册但并未通过邮箱验证的用户
* ————————0:未注册的用户（游客）
* ——————-30:注册但恶意上传头像的用户

### 忘记密码 GET /password/{phone}
向手机发送修改密码的验证码  
成功返回  
`{status:1}`  
失败返回  
`{status:-1}`

### 帐号重置 POST /password/{phone}/{md5(newPassword)}/{code}
成功返回  
`{status:1}`  
失败返回  
`{status:-1}`


***

# 资料查看编辑

***

### 资料编辑 POST /info
数据提交采取表单形式，可任意选择以下参数提交，重名提交将以最后的属性值为准。需要token,无有效token将返回http402。  
post参数
* userName:姓名
* userSex:性别，值只能为‘男’或‘女’
* headPhoto:上传大小不超过2M，格式为png/jpeg/jpg，服务器一旦捕获非法上传将返回http413，断开连接，并锁定用户rank为-30  
成功返回  
* userCity:六位城市码，如010101
* userDescription:个人描述
全部成功返回  
```
{
  status:1,
  successEdit:[headPhoto,name,sex,...],
  successEditInfo:{
                    headPhoto:'upload_054b75944d5e689d39f4cba393812993.png',
                    userName:'小明',
                    userSex:'男',
                    ...
                  },
  failEdit:[],
  failEditInfo:{}
}
```
部分成功返回
```
{
  status:-1,
  successEdit:[headPhoto,...],
  successEditInfo:{
                    headPhoto:'upload_054b75944d5e689d39f4cba393812993.png',
                    ...
                  },
  failEdit:[name,...],
  failEditInfo:{
                 userName:'非法字符',
                 userSex:'...'
                 ...
               }
}
```
全部失败返回
```
{
  status:-2,
  successEdit:[],
  successEditInfo:{},
  failEdit:[headPhoto,name,sex,...],
  failEditInfo:{
                 head_photo:'服务器错误',
                 userName:'...',
                 ...
               }
}
```
传入空值或全为无效值返回  
`{status:-3}`  
***

### 查看资料 GET /info/{id[/id[/...]]}/[item[/item[/...]]]
例子  
/info/1/2/headPhoto/name--------------------查询id为1和2用户的headPhoto和name属性值  
/info/1/2/headPhoto/name/3/4/sex----查询id为1和2用户的headPhoto和name属性值，查询id为3和4用户的sex属性值  
##### 注意，一套ID的用户必须是同一身份的，比如，/info/1/2/headPhoto/name中，id为1，2的用户必须身份相同
id可填0-10个，填0个默认查询用户自身资料  
item可填0及0以上个，填0个默认查询所有可查询的资料  
item可选参数  
* userName:姓名
* userSex:性别
* headPhoto:头像key
* userCity:六位城市码，如010101
* userDescription:用户简介
* status:用户类型，1为摄影师，2为普通用户,0表示未选身份
* r_time:用户注册时间，如，2015-09-19 16:13:03  
查询返回  
```
{
  status:1,
  results:[
           [
             {
               userId:1,
               isStar:1,//是否被收藏,0表示没有被收藏,1收藏
               userStar:10,//用户被收藏数,0表示没有
               headPhoto:'upload_054b75944d5e689d39f4cba393812993.png',
               userName:'hello',
               ...
             } ,
             ...
           ],
           ...
          ]
}
```

### 查看主页信息 GET/home[/userId]
userId不填默认为自己  
成功返回  
```
{
  status:1,
  userDatas:{
              userId:1,
              userName:'大大明',
              userSex:'女',
              userDescription:'hello world',
              userCity:'100100',
              headPhoto:'06d556092e83e759a1bf3ef75bd27d4f',
              status:1,
              isStar:1,
              userStar:3
  },
  albumDatas:{
                [
                   albumUid:'06d556092e83e759a1bf3ef75bd27d4f',
                   albumTitle:'test',
                   isStar:0,
                   albumStar:3,
                   albumDescrition:'albumDatas包含了album的绝大部分可读信息',
                   ...
                 ],
                 [
                   ...
                 ],
                 ...
  }
}
```
***

# 图片处理
##### Edited by lzh

***

### 操作图片 POST /album/new/{newPhotoCount}
newPhotoCount:上传的照片数量，一个相册最多上传10张  
POST参数
* albumTitle:相册标题
* albumDescription:相册描述  
* albumCity:相册所属地，必填
* albumType:服务类型,1表示家庭,2情侣,3朋友,4蜜月,5周年,6个人游
* chargeType:收费类型,1表示每单,2表示每小时,3表示每天,4表示面议  
* chargeValue:收费金额,面议不需要填  
成功返回  
```
{
    status:1,
    albumUid:'e3ef76b4d5d02b0eb6a1557a9cf78907', uploadToken:'U3_IEzs0bsE4BJvqhQNVcndPcL15bGsVEUBD7FQG:wQ4ofysef1R7IKnrziqtomqyDvI=:eyJzY29wZSI6Im15LWJ1Y2tldDpzdW5mbG93ZXIuanBnIiwiZGVhZGxpbmUiOjE0NTE0OTEyMDAsInJldHVybkJvZHkiOiJ7XCJuYW1lXCI6JChmbmFtZSksXCJzaXplXCI6JChmc2l6ZSksXCJ3XCI6JChpbWFnZUluZm8ud2lkdGgpLFwiaFwiOiQoaW1hZ2VJbmZvLmhlaWdodCksXCJoYXNoXCI6JChldGFnKX0ifQ==',
    keys:{
              coverPhotoKey:'asdfghj',
              otherKeys:['sdfggh','safdfds','ukkhc',...]
         }
}
```
创建失败返回  
`{status:-2}`  
超过允许创建相册数（5个）返回  
`{status:-3}`  

### 相册添加 POST /album/edit/{albumUid}/{newPhotoCount}/{coverPhotoId}/[deletePhotoId[/deletePhotoId[...]]]
newPhotoCount:新传图片数量，填0表示无新增，一个相册最多10张  
coverPhotoId:0表示更新  
POST参数
* albumTitle:相册标题
* albumDescription:相册描述
* albumCity:相册所属地，必填
* albumType:服务类型,1表示家庭,2情侣,3朋友,4蜜月,5周年,6个人游
* chargeType:收费类型,1表示每单,2表示每小时,3表示每天,4表示面议  
* chargeValue:收费金额,面议默认不需要填  
成功返回  
```
{
    status:1,
    uploadToken:'U3_IEzs0bsE4BJvqhQNVcndPcL15bGsVEUBD7FQG:wQ4ofysef1R7IKnrziqtomqyDvI=:eyJzY29wZSI6Im15LWJ1Y2tldDpzdW5mbG93ZXIuanBnIiwiZGVhZGxpbmUiOjE0NTE0OTEyMDAsInJldHVybkJvZHkiOiJ7XCJuYW1lXCI6JChmbmFtZSksXCJzaXplXCI6JChmc2l6ZSksXCJ3XCI6JChpbWFnZUluZm8ud2lkdGgpLFwiaFwiOiQoaW1hZ2VJbmZvLmhlaWdodCksXCJoYXNoXCI6JChldGFnKX0ifQ==',
    keys:{
              coverPhotoKey:'asdfghj',
              otherKeys:['sdfggh','safdfds','ukkhc',...]
         }
}
```
相册不存在或不属于该用户返回  
`{status:-2}`  
删除失败  
`{status:-6}`  
未找到正确图片  
`{status:-7}`  
超过单个相册的图片上限（10张）  
`{status:-8}`


### 删除相册 GET /album/delete/{albumUid}
成功返回  
`{status:1}`
相册不存在返回
`{status:-1}`

##### edited by xh

### 查看用户相册 GET /albumx/[userId[/userId[...]]]
userId 不填默认返回用户自身所有相册
成功返回  
```
{
  status:1,
  results:[
           [            
            {
              userId:1,
              albumUid:'e3ef76b4d5d02b0eb6a1557a9cf78907',
              albumTitle:'相册名',
              albumCity:'100100',
              albumType:1,
              albumDescription:'相册描述',
              chargeType:1,  
              chargeValue:'100',
              coverPhoto:'06d556092e83e759a1bf3ef75bd27d4f',
              sum:5,
              c_time:'2015-09-24 15:51:55',
              isStar:1,
              albumStar:10
            },
            ...
           ],
           ...
          ]
}
```
部分失败返回  
`{status:-1}`  
全部失败返回  
`{status:-2}`

### 查看相册 GET /albumx/{albumUid[/albumUid[...]]}
成功返回  
```
{
  status:1,
  results:[
            {
              userId:1,
              albumUid:'e3ef76b4d5d02b0eb6a1557a9cf78907',
              albumTitle:'相册名',
              albumDescription:'相册描述',
              albumCity:'100100',
              albumType:1,
              albumDescription:'相册描述',
              chargeType:1,  
              chargeValue:'100',
              coverPhoto:'06d556092e83e759a1bf3ef75bd27d4f',
              sum:5,
              c_time:'2015-09-24 15:51:55',
              isStar:0,
              albumStar:10,
              photoResults:[
                            {
                              'photoId':1,
                              'photoKey':'e3ef76b4d5d02b0eb6a1557a9cf78907'
                            },
                            ...
                           ]
            },
            ...
          ]
}
```
部分失败返回  
`{status:-1}`  
全部失败返回  
`{status:-2}`  

##### 附注，支持 GET /albumx/[userId]/[albumUid] 这种userId和albumUid混排的查询

***

# IM

***

### 注册IM用户 GET /im/md5(md5(password))
一般来讲，用户在注册的时候将自动为用户注册IM帐号。如登入IM不成功，可调用该API注册IM账户。  
IM账户为APP的用户ID  
IM密码为APP的用户密码连续两次md(5)  

***

# 搜索

***

### GET /search/[startPage[/pageNum]]/[item[/item[...]]]
starPage为搜索起始页数，不填默认为0  
pageNum为搜索结果数，不填默认为10  
item为搜索内容,不选默认本地搜索,可选内容有  
* 城市,可输入城市全称，如哈尔滨市，昌吉回族自治州;或简称，如哈尔滨，昌吉;或6位城市代码，如230100，652300
* 服务类型,比如，家庭,家庭游,family,家人,亲人,情侣,couple,朋友,闺蜜,friend,基友,三人游,蜜月,度蜜月,honeymoon,蜜月旅行,周年,结婚周年,纪念日
* 搜索模式,比如，摄影师,sheyingshi,photographer,表示只搜索摄影师;项目,xiangmu,服务,subject,project,service,fuwu,项目种类,服务种类,类别,leibie,表示只搜索服务;不出现上述item默认混合搜索  

##### 示例 GET /search/情侣/project/哈尔滨/family
搜索哈尔滨的主题为家庭游或者情侣游的项目，从第一页开始，显示最多10条  
  
成功返回  
```
{
  status:1,
  startPage:0,
  pageNum:10,
  results:[
             {
                resultType:1,//搜索结果类型，1表示服务，2表示摄影师，不同类型数据结构不一样
                albumUid:'e3ef76b4d5d02b0eb6a1557a9cf78907',
                albumTitle:'旅行跟拍',
                albumType:1,
                chargeType:1,
                chargeValue:'100',
                coverPhoto:'e3ef76b4d5d02b0eb6a1557a9cf78907',
                isStar:1,
                albumStar:10,
                userDatas:{
                            userId:1,
                            userName:'小鸣',
                            userSex:'男',
                            headPhoto:'e3ef76b4d5d02b0eb6a1557a9cf78907',
                          }
             },
             {
                resultType:2,
                userId:2,
                userName:'大鸣',
                userSex:'男',
                headPhoto:'e3ef76b4d5d02b0eb6a1557a9cf78907',
                userDescription:'人生如梦,一樽还酹江月',  
                isStar：0,              
                userStar:10,//用户被收藏量
                albumDatas:[//至多显示4个相册
                             {
                               albumUid:'e3ef76b4d5d02b0eb6a1557a9cf78907',
                               albumTitle:'婚纱照',
                               albumType:1,
                               coverPhoto:'e3ef76b4d5d02b0eb6a1557a9cf78907'
                             },
                             ...
                           ]
             },
             ...
          ]
}
```

***

# 收藏

***
### 添加收藏 GET /star/[userId] OR GET /star/[albumUid]
userId不选或填用户本身，返回用户的收藏  
成功返回  
```
{
  status:1,
  results:[
            {
                resultType:1,//收藏结果类型，1表示服务，2表示摄影师，不同类型数据结构不一样
                albumUid:'e3ef76b4d5d02b0eb6a1557a9cf78907',
                albumTitle:'旅行跟拍',
                albumType:1,
                chargeType:1,
                chargeValue:'100',
                coverPhoto:'e3ef76b4d5d02b0eb6a1557a9cf78907',
                albumStar:10,
                userDatas:{
                            userId:1,
                            userName:'小鸣',
                            userSex:'男',
                            headPhoto:'e3ef76b4d5d02b0eb6a1557a9cf78907',
                          }
             },
             {
                resultType:2,
                userId:2,
                userName:'大鸣',
                userSex:'男',
                headPhoto:'e3ef76b4d5d02b0eb6a1557a9cf78907',
                userDescription:'人生如梦,一樽还酹江月',
                userStar:10,//用户被收藏量
                albumDatas:[//至多显示4个相册
                             {
                               albumUid:'e3ef76b4d5d02b0eb6a1557a9cf78907',
                               albumTitle:'婚纱照',
                               albumType:1,
                               coverPhoto:'e3ef76b4d5d02b0eb6a1557a9cf78907'
                             },
                             ...
                           ]
             },
             ...
          ]
}
```
填其他用户表示收藏或取消收藏其他用户  
收藏成功返回  
`{status:1}`  
取消收藏成功返回  
`{status:2}`  
失败返回  
`{status:-1}`

***

# 第三方登入

***

### 登入或查看 GET /third_login/[currentPath/][type/data]
通过web页面授权，必须填写currentPath，为登入成功后的回调地址(仅为urlPath)。app授权不需填。  
不填type/data表示查看用户第三方绑定情况  
成功返回  
```
{
  status:1,
  bindAccount:['weibo','wechat']
}
```  
如果是通过app授权,type/data可选  
* wechat/accessToken  
* weibo/accessToken  

如果是通过web页面授权，回调地址填写  
* wechat/
* weibo/  

##### 注意结尾要有‘/’
授权失败返回  
`{status:-1}`  
首次成功登入返回  
`{status:2,accessTpye:'weibo',accessToken:'6b969524a0b9cdac19ea35074bc634e9',currentPath:'xhxhxh'}//currentPath表示登入后回跳页面`  
登入成功但未补全个人信息返回  
`{status:3,token:"6b969524a0b9cdac19ea35074bc634e9",userId:0，easemob:'6b969524a0b9cdac19ea35074bc634e9'}`  
成功登入返回  
```
{
  status:1,
  token:"6b969524a0b9cdac19ea35074bc634e9",
  userId:0，
  easemob:'6b969524a0b9cdac19ea35074bc634e9',
  userDatas:{
              userName:'小小明',
              userSex:'女',
              headPhoto:'upload_054b75944d5e689d39f4cba393812993.png',
              userCity:'100100'
  },
  currentPath:'xhxhxh'
}
```  

### 注册和（或）绑定 POST /third_login[/currentPath]
currentPath为成功后回调地址，不填默认首页  
POST可选：  
* status:身份，1表示摄影师，2表示普通用户。不选默认status为1。
* phone:电话号码
* pwd:md5(password)
* wechatAccessToken:微信accessToken
* weiboAccessToken:微博accessToken  

如，POST了 wechatAccessToken和weiboAccessToken，若无有效登入token，表示注册新帐号并绑定微博微信;若已登入，表示当前帐号绑定微博微信  

授权失败返回  
`{status:-1}`  
成功登入返回  
```
{
  status:1,
  token:"6b969524a0b9cdac19ea35074bc634e9",
  userId:0，
  easemob:'6b969524a0b9cdac19ea35074bc634e9',
  userDatas:{
              userName:'小小明',
              userSex:'女',
              headPhoto:'upload_054b75944d5e689d39f4cba393812993.png',
              userCity:'100100'
  },
  currentPath:'xhxhxh'
}
```  
成功登入但第三方信息获取不全返回  
`{status:3,token:"6b969524a0b9cdac19ea35074bc634e9",userId:0，easemob:'6b969524a0b9cdac19ea35074bc634e9'}`  

### 取消绑定 DELETE /third_login/{item[/item[...]}
item可选  
* weibo
* wechat
* qq  

成功返回  
`{status:1}`  
失败返回  
`{status:-1}`  
因解绑后无登入帐号而失败返回  
`{status:-2}`

***

# 返回码

***

### 错误码
* 非法参数：{status:-4}
* 参数缺失：{status:-5}
* 数据库连接错误：{status:-1000}  
* 上传表单错误：{status:-1001}