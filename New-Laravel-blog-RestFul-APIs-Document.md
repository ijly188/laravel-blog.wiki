# Laravel-blog Restful APIs Document (https://www.taiwan7tea.com.tw)

##### 上傳圖片
1. [上傳圖片](#上傳圖片-上傳圖片) （ 前端串接OK ）
##### 後台使用者系統權限
1. [後台人員-登入](#後台人員-登入) （ 前端串接OK ）
2. [後台人員-登出](#後台人員-登出) （ 前端串接OK ）
3. [後台人員-獲取使用者AsideMenu](#後台人員-獲取使用者側邊欄資訊) （ 前端串接OK ）

##### 系統使用者管理
##### 系統維護管理

## 上傳圖片
#### 上傳圖片-上傳圖片
```
[API_URL]: /api/upload-picture
[Method]: POST
[Header]:
  Accept application/json (允許接受 json 格式)
[Input]:
  {
    "previous_url": "http://QBurger.jpg", // 愈刪除圖片之URL，若無需刪除則無此key
    "picture": file, // 愈上傳之圖片檔
    "type": "big_pic", // 愈上傳圖片之類型
  }
[成功回應]:
{
    "success": true,
    "message": "圖片上傳成功",
    "data": "http://taiwanseventea.s3.ap-northeast-1.amazonaws.com/store/big-6a241a7a-28bb-406c-973b-1f281895bc93.jpg"
}
[失敗回應]:
{
    "success": false,
    "message": "圖片類型錯誤或上傳失敗",
    "data": ""
}
```
## 後台使用者系統權限
#### 後台人員-登入
```
[API_URL]: /api/login
[Method]: POST
[Header]:
  Accept application/json (允許接受 json 格式)
[Input]:
  {
    "username": "admin",
    "password": "123456"
  }
[成功回應]:
  {
    "success": true,
    "message": "登入成功",
    "data": {
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwczpcL1wvN3RlYS1iYWNrLnRlc3RcL2FwaVwvbG9naW4iLCJpYXQiOjE1NjA0MDc1MzQsImV4cCI6MTU2MDQxMTEzNCwibmJmIjoxNTYwNDA3NTM0LCJqdGkiOiJDa2NMTVNXcXVlM0pZU1JyIiwic3ViIjoyNDcsInBydiI6ImY5MzA3ZWI1ZjI5YzcyYTkwZGJhYWVmMGUyNmYwMjYyZWRlODZmNTUifQ.d2lTt7Bxuo7Nbdq014hyQqvc3fo_fFVZsLxQd3yY9t8"
    }
  }
[失敗回應]:
  {
    "success": false,
    "message": "帳號或密碼錯誤",
    "data": ""
  }
```
#### 後台人員-登出
```
[API_URL]: /api/logout
[Method]: POST
[Header]:
  Accept : application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
  }
[成功回應]:
  {
    "success": true,
    "message": "登出成功",
    "data": ""
  }
[失敗回應]:
  {
    "success": false,
    "message": "Token Signature could not be verified.",
    "data": ""
  }
```
#### 後台人員-獲取使用者側邊欄資訊
```
[API_URL]: /api/get-aside-menu
[Method]: GET
[Header]:
  Accept : application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
  }
[成功回應]:
  {
    "success": true,
    "message": "取得Menu",
    "data": {
        "user": "admin",
        "main_menu": [
            {
                "name": "店家報表",
                "icon": "icon-report",
                "route": "/store-report",
                "children": []
            },
            {
                "name": "訂單記錄",
                "icon": "icon-order",
                "route": "/orders-record",
                "children": []
            },
            {
                "name": "飲料管理",
                "icon": "icon-drink",
                "route": "/category-manage",
                "children": [
                    {
                        "name": "分類列表",
                        "route": "/category-manage"
                    },
                    {
                        "name": "飲品列表",
                        "route": "/item-manage"
                    },
                    {
                        "name": "加料列表",
                        "route": "/add-stuff"
                    }
                ]
            },
            {
                "name": "分店管理",
                "icon": "icon-store",
                "route": "/store-category",
                "children": [
                    {
                        "name": "店家分類",
                        "route": "/store-category"
                    },
                    {
                        "name": "店家列表",
                        "route": "/store-list"
                    }
                ]
            }
        ]
    }
}
[失敗回應]:
  {
    "success": false,
    "message": "使用者未啟用",
    "data": ""
  }
  {
    "success": false,
    "message": "Token Signature could not be verified.",
    "data": ""
  }
