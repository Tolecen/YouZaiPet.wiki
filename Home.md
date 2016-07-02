# DB

## schema

### sm_user

```
alter table `sm_user` add `background_img` varchar(255) DEFAULT '' NOT NULL comment '背景图';
alter table `sm_user` add `channel` varchar(32) DEFAULT '' NOT NULL comment '渠道';
alter table `sm_user` add `source` varchar(255) DEFAULT '' NOT NULL comment '注册来源';
alter table `sm_user` add `imei` varchar(255) DEFAULT '' NOT NULL comment '设备标识';
alter table `sm_user` add `imsi` varchar(255) DEFAULT '' NOT NULL comment '设备标识';
```

## data

```
source /Users/lingkun/AliDrive/work/bbp/db/sp_decoration.sql
source /Users/lingkun/AliDrive/work/bbp/db/sp_gift_bag_decoration.sql
source /Users/lingkun/AliDrive/work/bbp/db/sp_gift_bag.sql
source /Users/lingkun/AliDrive/work/bbp/db/sp_group_decoration.sql
source /Users/lingkun/AliDrive/work/bbp/db/sp_group.sql
source /Users/lingkun/AliDrive/work/bbp/db/sp_pet_gift_bag.sql
source /Users/lingkun/AliDrive/work/bbp/db/sp_tab.sql
```

## 备忘
ac_pet
pt_petalk
pt_petalk_interaction
pt_tag
sm_user
sp_decoration
sp_gift_bag


# API

** 所有请求，均需携带以下信息 **

```
  "apiVersion":"2", -- 该项删除
  "channel":"001",
  "sim":"13520586666",
  "version":"1.0.0", -- 从该版本起始 
  "model":"HTC Desire",
  "platform":"android",
  "ipAddr":"",
  "macAddr":"",
  "imei":"3434343434534534",
  "imsi":"460023123123123"
```

## Register

### 0101. 用户注册
```
  "command":"register",
  "options":"register",

  "username":"15810167906",
  "password":"111111",
  "nickname":"爱惜",
  "type":"0",
  "head":"http://www.bbp.com/head/1.jpg",
  "mobile":"15810167906",
  "email":"dongxz0323@163.com",
  "address":"北京北京",
```

## Login
### 0201. 用户登录
```
  "command":"login",
  "options":"login",

  "username":"15810167906",
  "password":"111111",
```

## Logout
### 0301. 用户退出
```
  "command":"logout",
  "options":"logout",

  "userId":"15810167906",
  "sessionToken":"N08XnftF",
```

## Account

### 0401. 检查用户名是否可用
```
{
  "command":"account",
  "options":"checkUsername",

  "username":"15810167906",
}
```

### 0402. 获取用户信息
```
{
  "command":"account",
  "options":"userInfo",

  "userId":"1",
}
```

### 0403. 重置密码
```
{
  "command":"account",
  "options":"restPw",

  "username":"15810167906",
  "password":"222222",
}
```

### 0404. 修改密码
```
{
  "command":"account",
  "options":"updtPw",

  "userId":"1",
  "password":"222222",
  "newPassword":"111111",
}
```

### 0405. 校验码生成
```
{
  "command":"account",
  "options":"generateCaptcha",

  "phoneNum":"15810167906",
  "type":"001",
}
```

### 0406. 校验码验证
```
{
  "command":"account",
  "options":"verifyCaptcha",

  "phoneNum":"15810167906",
  "type":"001",
  "code":"434917",
}
```

## Pet

### 0501. 获取宠物
```
  "command":"pet",
  "options":"one",

  "petId":"2",
```
### 0502. 获取用户宠物
```
  "command":"pet",
  "options":"user",

  "userId":"1",
```
### 0503. 获取推荐热门宠物
```
  "command":"pet",
  "options":"recommend",

  "pageSize":"6",
```
### 0504. 添加宠物
```
  "command":"pet",
  "options":"create",

  "userId":"1",
  "headPortrait":"http://petalk.bbp.com/img/avatar/20140911/C729CF48BE1C491488DD54D06920AB29.jpg",
  "backgroundImg":"http://petalk.bbp.com/img/background/20140911/C729CF48BE1C491488DD54D06920AB29.jpg",
  "nickname":"李维尼",
  "gender":"1",
  "type":"1003",
  "birthday":"1368374400000",
  "address":"海淀区",
```
### 0505. 修改宠物
```
  "command":"pet",
  "options":"update",

  "id":"1",
  "userId":"1",
  "headPortrait":"http://petalk.bbp.com/img/avatar/20140911/C729CF48BE1C491488DD54D06920AB29.jpg",
  "backgroundImg":"http://petalk.bbp.com/img/background/20140911/C729CF48BE1C491488DD54D06920AB29.jpg",
  "nickname":"李维尼",
  "gender":"1",
  "type":"1003",
  "birthday":"1368374400000",
  "address":"海淀区",
```
### 0506. 删除宠物
```
  "command":"pet",
  "options":"delete",

  "id":"2",
```
### 0507. 激活宠物
```
  "command":"pet",
  "options":"active",

  "id":"1",
```

##
### 0601. 关注
```
  "command":"petfans",
  "options":"focus",

  "petId":"1",
  "fansPetId":"2",
```
### 0602. 批量关注
```
  "command":"petfans",
  "options":"batchFocus",

  "petId":"10,4,13,103",
  "fansPetId":"5",
```
### 0603. 取消关注
```
  "command":"petfans",
  "options":"cancelFocus",

  "petId":"10",
  "fansPetId":"5",
```
### 0604. 我的粉丝
```
  "command":"petfans",
  "options":"findFans",

  "petId":"61",
  "currPetId":"1",
  "pageIndex":"0",
  "pageSize":"10",
```
### 0605. 我的关注
```

```

## Petalk
### 0701. 说说创建
```
  "command":"petalk",
  "options":"create",

  "userId":"1",
  "petalkDTO": {
    "model":"0",
    "thumbUrl": "http://testpetalk.qiniudn.com\/img\/content\/20141216\/4116B4796D5B401D8C8B62477AABF854.jpg",
    "photoUrl": "http://testpetalk.qiniudn.com\/img\/content\/20141216\/EE42FDCE413E40939ED9193D30034E6D.jpg",
    "audioUrl": "http://testpetalk.qiniudn.com\/audio\/comment\/20141216\/5B0D6E01A00840069864B917125319BE.wav",
    "audioSecond": "4",
    "positionName": "北京市市辖区·丰台区",
    "positionLon": "116.384964",
    "positionLat": "39.838936",
    "description": "说说描述...",
    "decorations": [
      {
        "decorationId": "6",
        "height": "0.281250",
        "width": "0.281250",
        "rotationX": "0.000000",
        "rotationY": "0.000000",
        "rotationZ": "0.000000",
        "centerY": "0.500000",
        "centerX": "0.500000"
      }
    ],
    "tags": [
      {
        "id": "3"
      }
    ]
  },
```
### 0702. 说说获取
```
  "command":"petalk",
  "options":"one",

  "petalkId":"12",
  "currPetId":"5",
```
### 0703. 说说删除
```
  "command":"petalk",
  "options":"delete",

  "petalkId":"362",
```

### 0704_关注广场说说列表
```
  "command":"petalk",
  "options":"focusList",

  "petId":"1",
  "id":"",
  "pageSize":"10",
```

### 0705_热门说说列表
```
  "command":"petalk",
  "options":"hotList",

  "petId":"1",
  "pageIndex":"0",
  "pageSize":"10",
```
### 0706_用户说说列表
```
  "command":"petalk",
  "options":"userList",

  "petId":"1",
  "type":"C",
  "id":"",
  "pageSize":"20",
  "currPetId":"61",
```
### 0707_标签说说列表
```
  "command":"petalk",
  "options":"tagList",

  "tagId":"1",
  "petId":"1",
  "pageIndex":"0",
  "pageSize":"10",
```
### 0708_同品种宠物的说说列表
```
  "command":"petalk",
  "options":"petBreed",

  "code":"1003",
  "currPetId":"1",
  "pageIndex":"0",
  "pageSize":"10",
```
### 0709_频道说说列表
```
  "command":"petalk",
  "options":"channel",

  "code":"hot",
  "petId":"1",
  "pageIndex":"0",
  "pageSize":"10",
```
### 0710_所有说说列表
```
  "command":"petalk",
  "options":"all",

  "currPetId":"1",
  "pageIndex":"0",
  "pageSize":"10",
```

## Tag
### 0801_全部说说标签列表
```
  "command":"tag",
  "options":"all",
```

### 0802_置顶说说标签列表
```
  "command":"tag",
  "options":"top",
```

### 0803_根据ID获取标签
```
  "command":"tag",
  "options":"one",

  "tagId":"1",
```

### 0804_创建说说标签
```
  "command":"tag",
  "options":"create",

  "keyword":"test_tag",
  "currPetId":"1",
```

### 0805_搜索说说标签
```
  "command":"tag",
  "options":"search",

  "keyword":"test_tag",
  "currPetId":"1",
  "pageIndex":"0",
  "pageSize":"10",
```

### 0806_热门说说标签
```
  "command":"tag",
  "options":"hot",
```


## interaction
### 0901_说说互动创建
```
  "command":"interaction",
  "options":"create",

  "petalkId":"12",
  "type":"C",
  "petId":"1",
  "aimPetId":"1",
  "comment":"你妹啊！！！",
  "audioUrl":"sssss",
  "audioSecond":"10",
```

### 0902_说说分享
```
  "command":"interaction",
  "options":"share",

  "petalkId":"12",
  "petId":"1",
```

### 0903_说说互动删除
```
  "command":"interaction",
  "options":"delete",

  "id":"18",
```

### 0904_取消赞
```
  "command":"interaction",
  "options":"cancelFavour",

  "type":"F",
  "petalkId":"3",
  "petId":"2",
```

### 0905_说说互动分页
```
  "command":"interaction",
  "options":"list",

  "petalkId":"12",
  "petId":"1",
  "type":"F",
  "id":"",
  "pageSize":"10",
```


## mall
### 1001_犬种字母表
```
  "command":"mall",
  "options":"dogTypeAlphabet",
```

### 1002_犬种体型
```
  "command":"mall",
  "options":"dogTypeSize",
```

### 1003_狗狗详情
```
  "command":"mall",
  "options":"dogDetail",

  "id":"1090",
```

### 1004_狗狗搜索（不带任何查询条件即为所有的列表）
```
  "command":"mall",
  "options":"dogSearch",

  "type":"6",
  "size":"1",
  "sex":"1",
  "sellPrice":"3000_6000",
  "area":"410225",
  "age":"0_3",
  "shopId":"829",
  "pageIndex":"1",
  "pageSize":"10",
```

### 1005_狗狗用品详情
```
  "command":"mall",
  "options":"generalDetail",

  "id":"33",
```

### 1006_狗狗用品搜索
```
  "command":"mall",
  "options":"generalSearch",

  "name":"雪山",
  "pageIndex":"1",
  "pageSize":"10",
```

### 1007_地区列表
```
  "command":"mall",
  "options":"area",

  "id":"0",
```

### 1008_犬舍详情
```
  "command":"mall",
  "options":"shopDetail",

  "shopId":"6",
```

### 1009_犬舍搜索
```
  "command":"mall",
  "options":"shopSearch",

  "shopName":"犬舍",
  "pageIndex":"1",
  "pageSize":"10",
```





