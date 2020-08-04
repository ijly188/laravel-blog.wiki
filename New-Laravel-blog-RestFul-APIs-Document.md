# Laravel-blog Restful APIs Document

##### 前台會員登入
1. [前台會員-登入](#前台會員-登入)
2. [前台會員-登出](#前台會員-登出)
3. [前台會員-寄送手機驗證碼](#前台會員-寄送手機驗證碼)
4. [前台會員-確認手機及驗證碼](#前台會員-確認手機及驗證碼)
5. [前台會員-送出註冊資訊](#前台會員-送出註冊資訊)
6. [前台會員-傳送忘記密碼手機驗證碼](#前台會員-傳送忘記密碼手機驗證碼)
7. [前台會員-確認忘記密碼驗證資訊](#前台會員-確認忘記密碼驗證資訊)
8. [前台會員-忘記密碼設定新密碼](#前台會員-忘記密碼設定新密碼)

##### 上傳圖片
1. [上傳圖片](#上傳圖片-上傳圖片)

##### 系統服務
1. [系統服務-取得系統服務狀態](#系統服務-取得系統服務狀態)
2. [系統服務-更新系統服務狀態](#系統服務-更新系統服務狀態)

##### 後台使用者系統權限
1. [後台人員-登入](#後台人員-登入)
2. [後台人員-登出](#後台人員-登出)
3. [後台人員-獲取使用者AsideMenu](#後台人員-獲取使用者側邊欄資訊)

##### 系統使用者管理
##### 後台會員列表
1. [會員列表-獲取所有會員資訊](#會員列表-獲取所有會員資訊)
2. [會員列表-獲取會員詳細資訊](#會員列表-獲取會員詳細資訊)
3. [會員列表-獲取搜尋會員資料](#會員列表-獲取搜尋會員資料)
4. [會員列表-修改會員詳細資料](#會員列表-修改會員詳細資料)
5. [會員列表-刪除會員](#會員列表-刪除會員)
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
## 前台會員權限
#### 前台人員-登入
```
[API_URL]: /api/login
[Method]: POST
[Header]:
  Accept application/json (允許接受 json 格式)
[Input]:
  {
    "username": "test",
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
#### 前台人員-登出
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
#### 前台會員-寄送手機驗證碼
```
[API_URL]: /send-phone-sms
[Method]: POST
[Header]:
  Accept : application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
      "phone": "0960123456"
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
    "message": "驗證碼發送頻繁，請過123秒再試"
    "data": ""
  }
```
#### 前台會員-確認手機及驗證碼
```
[API_URL]: /api/register/check-register-code
[Method]: POST
[Header]:
  Accept application/json (允許接受 json 格式)
[Input]:
  {
    "phone": "0960123456",
    "validator_code": "123456"
  }
[Output]:
  result:
    true 成功
    false 失敗
  message:
    未知的訊息
[成功回應]:
  {
    "success": true,
    "message": "進入設定帳戶資料頁面",
    "data": ""
  }
[失敗回應]:
  {
    "success": false,
    "message": "手機或驗證碼輸入錯誤"
    "data": ""
  }
```
#### 前台會員-送出註冊資訊
```
[API_URL]: /api/register/register
[Method]: POST
[Header]:
  Accept application/json (允許接受 json 格式)
[Input]:
  {
    "username":"test123456",           //必填
    "name":"測試",                     //選填
    "password":"123456",              //必填
    "password_confirmation":"123456"  //必填
    "sex":"male",                     //選填,男：male、女：female、null
    "phone":"0912345678",             //必填
    "validator_code":"123456",       //必填
  }
[Output]:
  result:
    true 成功
    false 失敗
  message:
    未知的訊息
[成功回應]:
  {
    "success": true,
    "message": "註冊成功",
    "data": ""
  }
[失敗回應]:
  {
    "success": false,
    "message": "手機號碼錯誤，查無資料。",
    "data": ""
  }
```
#### 前台會員-傳送忘記密碼手機驗證碼
```
[API_URL]: /api/send-forgot-password-sms
[Method]: POST
[Header]:
  Accept application/json (允許接受 json 格式)
[Input]:
  {
    "username": "test123456",
    "phone": "0912345678"
  }
[Output]:
  result:
    true  成功
    false 失敗
  message:
    未知的訊息
[成功回應]:
  {
    "success": true,
    "message": "發送成功",
    "data": ""
  }
[失敗回應]:
  {
    "success": false,
    "message": "驗證碼發送頻繁，請過123秒再試。",
    "data": ""
  }
  {
    "success": false,
    "message": "會員資訊錯誤",
    "data": ""
  }
```
#### 前台會員-確認忘記密碼驗證資訊
```
[API_URL]: /api/check-forgot-password-code
[Method]: POST
[Header]:
  Accept application/json (允許接受 json 格式)
[Input]:
  {
    "username": "test123456",
    "phone": "0912345678",
    "validator_code":"123456"
  }
[Output]:
  result:
    true  成功
    false 失敗
  message:
    未知的訊息
[成功回應]:
  {
    "success": true,
    "message": "資料正確驗證成功進入重設密碼頁",
    "data": ""
  }
[失敗回應]:
  {
    "success": false,
    "message": "查無此帳號",
    "data": ""
  }
```
#### 前台會員-忘記密碼設定新密碼
```
[API_URL]: /api/reset-password
[Method]: POST
[Header]:
  Accept application/json (允許接受 json 格式)
[Input]:
  {
    "username": "test123456",
    "phone": "0912345678",
    "password": "654321",
    "password_confirmation": "654321",
    "validator_code": "123456",
  }
[Output]:
  result:
    true  成功
    false 失敗
  message:
    未知的訊息
[成功回應]:
  {
    "success": true,
    "message": "重設密碼成功",
    "data": ""
  }
[失敗回應]:
  {
    "success": false,
    "message": "帳號輸入錯誤",
    "data": ""
  }
```

## 系統服務
#### 系統服務-取得系統服務狀態
```
[API_URL]: /api/check-service
[Method]: GET
[Header]:
  Accept application/json (允許接受 json 格式)
[Input]:
  {
    
  }
[成功回應]:
{
    "success": true,
    "message": "取得系統設定",
    "data": [
        {
            "maintain_mode": 0
        }
    ]
}
[失敗回應]:
{
    
}
```
#### 系統服務-更新系統服務狀態
```
[API_URL]: /api/update-service
[Method]: POST
[Header]:
  Accept application/json (允許接受 json 格式)
[Input]:
  {
    "systemconfig": "maintain_mode",
    "systemconfigstatus": 0
  }
[成功回應]:
{
    "success": true,
    "message": "更新系統設定成功",
    "data": ""
}
[失敗回應]:
{
    "success": true,
    "message": "更新系統設定失敗",
    "data": ""
}
```

## 後台使用者系統權限
#### 後台人員-登入
```
[API_URL]: /api/backstage-login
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
[API_URL]: /api/backstage-logout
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
```

## 會員列表
#### 會員列表-獲取所有會員資訊
```
[API_URL]: /api/get-members-list/{tag?}?page={page}
[Method]: GET
[Header]:
  Accept: application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
   tag : tag為會員列表的顯示排序畫面選單(tag為'all'表示依照會員編號(舊到新)、tag為'1'表示依照會員編號(新到舊)、tag為'2'表示依照消費金額（高到低)、tag為'3'表示依照累積訂單數（多到少))
   page : 頁數
  }

[成功回應]:
  {
    "success": true,
    "message": "成功顯示會員列表",
    "data": {
        "pagination": {
            "current_page": 1,
            "total_page": 4,
            "has_pre": false,
            "has_next": 2
        },
        "member_list": [
            {
                "id": 1,
                "name": "比嘎啾",
                "username": "pikachu",
                "phone": "0974524193",
                "member_level": "platinum",
                "total_order": 11,
                "created_at": "2020-03-13",
                "totalCost": 5145
            }
        ]
    }
  }
[失敗回應]:
  {
    "success" => true,
    "message" => "超出頁數",
    "data" => "",
  }
  {
    "success" => false,
    "message" => "格式錯誤",
    "data" => "",
  }
```
#### 會員列表-獲取會員詳細資訊
```
[API_URL]: /api/get-member/{memberId?}
[Method]: GET
[Header]:
  Accept: application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
   memberId = 會員id
  }

[成功回應]:
  {
    "success" => true,
    "message" => "成功顯示會員詳細資訊",
    "data": {
        "id": 1,
        "name": "Jacques",
        "username": "rachelle03",
        "phone": "0956605387",
        "member_level": "diamond",
        "email": "breitenberg.dawn@hotmail.com"
    }
}
[失敗回應]:
  {
    "success" => true,
    "message" => "查無此會員",
    "data": ""
  }
  {
    "success" => false,
    "message" => "格式錯誤",
    "data":
  }
```
#### 會員列表-獲取搜尋會員資料
```
[API_URL]: /api/search-member/{data?}
[Method]: GET
[Header]:
  Accept: application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
    data : 0987878878(輸入姓名或帳號或手機)
  }

[成功回應]:
  {
    "success": true,
    "message": "成功顯示會員資訊",
    "data": {
        "id": 186,
        "name": "Zoe",
        "username": "skyla38",
        "phone": "0945452145",
        "member_level": "diamond",
        "created_at": "1970-01-01"
    }
  }
[失敗回應]:
  {
    'success' => false,
    'message' => '請輸入搜尋條件',
    'data' => '',
  }
  {
    "success" => true,
    "message" => "查無資訊",
    "data":
  }
```
#### 會員列表-修改會員詳細資料
```
[API_URL]: /api/update-member-detail
[Method]: POST
[Header]:
  Accept: application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
    memberId = 1(代表要修改的那個會員的id)
    type = name (有name和phone和email)
    data = Tom (type輸name，data輸Tom，type輸phone，data輸0970000000，type輸email，data輸taiwanNoOne@gmail.com)
  }

[成功回應]:
  {
    "success" => true,
    "message" => "成功更新會員資料",
    "data" => ''
  }
[失敗回應]:
  {
    'success' => false,
    'message' => 'The data format is invalid.',
    'data' => '',
  }
  {
    "success" => true,
    "message" => "更新會員資料失敗",
    "data":
  }
```
#### 會員列表-刪除會員
```
[API_URL]: /api/delete-member
[Method]: POST
[Header]:
  Accept: application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
    memberId = 1(代表要修改的那個會員的id)
  }

[成功回應]:
  {
    "success" => true,
    "message" => "成功更新會員資料",
    "data" => ''
  }
[失敗回應]:
  {
    'success' => false,
    'message' => 'The data format is invalid.',
    'data' => '',
  }
  {
    "success" => true,
    "message" => "更新會員資料失敗",
    "data":
  }
```