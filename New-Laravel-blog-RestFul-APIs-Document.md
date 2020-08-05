# Laravel-blog Restful APIs Document

##### 前台會員
1. [前台會員-登入](#前台會員-登入)
2. [前台會員-登出](#前台會員-登出)
3. [前台會員-寄送手機驗證碼](#前台會員-寄送手機驗證碼)
4. [前台會員-確認手機及驗證碼](#前台會員-確認手機及驗證碼)
5. [前台會員-送出註冊資訊](#前台會員-送出註冊資訊)
6. [前台會員-傳送忘記密碼手機驗證碼](#前台會員-傳送忘記密碼手機驗證碼)
7. [前台會員-確認忘記密碼驗證資訊](#前台會員-確認忘記密碼驗證資訊)
8. [前台會員-忘記密碼設定新密碼](#前台會員-忘記密碼設定新密碼)
9. [前台會員-文章列表](#前台會員-文章列表)
10. [前台會員-個人文章列表](#前台會員-個人文章列表)
11. [前台會員-個人文章細節](#前台會員-個人文章細節)
12. [前台會員-新增個人文章](#前台會員-新增個人文章)
13. [前台會員-修改個人文章](#前台會員-修改個人文章)
14. [前台會員-刪除個人文章](#前台會員-刪除個人文章)

##### 上傳圖片
1. [上傳圖片](#上傳圖片-上傳圖片)

##### 系統服務
1. [系統服務-取得系統服務狀態](#系統服務-取得系統服務狀態)
2. [系統服務-更新系統服務狀態](#系統服務-更新系統服務狀態)

##### 後台使用者系統權限
1. [後台人員-登入](#後台人員-登入)
2. [後台人員-登出](#後台人員-登出)
3. [後台人員-獲取使用者AsideMenu](#後台人員-獲取使用者側邊欄資訊)

##### 後台會員列表
1. [會員列表-獲取所有會員資訊](#會員列表-獲取所有會員資訊)
2. [會員列表-獲取會員詳細資訊](#會員列表-獲取會員詳細資訊)
3. [會員列表-獲取搜尋會員資料](#會員列表-獲取搜尋會員資料)
4. [會員列表-修改會員詳細資料](#會員列表-修改會員詳細資料)
5. [會員列表-刪除會員](#會員列表-刪除會員)

##### 系統使用者管理
1. [後台使用者-新增後台使用者](#後台使用者-新增後台使用者)
2. [後台使用者-後台使用者列表](#後台使用者-後台使用者列表)
3. [後台使用者-後台使用者細節](#後台使用者-後台使用者細節)
4. [後台使用者-搜尋後台使用者](#後台使用者-搜尋後台使用者)
5. [後台使用者-更新後台使用者](#後台使用者-更新後台使用者)
6. [後台使用者-刪除後台使用者](#後台使用者-刪除後台使用者)

##### 後台文章管理
1. [後台會員-新增個人文章](#後台會員-新增個人文章)
2. [後台會員-修改個人文章](#後台會員-修改個人文章)
3. [後台會員-刪除個人文章](#後台會員-刪除個人文章)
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
#### 前台會員-文章列表
```
[API_URL]: /api/articles-list
[Method]: GET
[Header]:
  Accept application/json (允許接受 json 格式)
[Input]:
  {
    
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
    "message": "成功顯示文章列表",
    "data": {
        "pagination": {
            "current_page": 1,
            "total_page": 7,
            "has_pre": false,
            "has_next": 2
        },
        "article_list": [
            {
                "id": 199,
                "member_id": "0",
                "title": "autem",
                "content": "Nobis id consectetur et sunt. Beatae culpa dolor et accusamus occaecati tempora. Asperiores impedit enim doloremque explicabo. Numquam nisi dolorem officiis.",
                "content_image_url": "\"http://www.brekke.com/eum-exercitationem-libero-nobis-quaerat-sed.html\""
            },
            {
                "id": 198,
                "member_id": "1",
                "title": "ut",
                "content": "Molestiae vel id fugiat quisquam nihil. Accusamus dolorem quaerat qui. Maxime ex sed voluptates distinctio iste dolorem sit cum. Accusamus aut doloremque ut ex at sapiente.",
                "content_image_url": "\"https://www.goyette.com/velit-excepturi-eum-doloremque-deleniti-aut-alias\""
            },
            {
                "id": 196,
                "member_id": "10",
                "title": "excepturi",
                "content": "Unde tempora accusamus fugit cupiditate. Est molestiae qui facilis natus quasi corporis vitae. Laboriosam aut temporibus et quae ipsam voluptas. Beatae architecto alias fugiat delectus.",
                "content_image_url": "\"http://www.little.com/culpa-non-molestiae-iure-enim-quia-numquam-vero\""
            },
            {
                "id": 195,
                "member_id": "5",
                "title": "quia",
                "content": "Tenetur repellat quidem quo et ullam. Dolores qui corrupti rerum dolor hic omnis. Impedit quis est iusto aperiam. Velit occaecati consequatur quia porro aut et.",
                "content_image_url": "\"https://monahan.com/eum-est-dolor-ut.html\""
            },
            {
                "id": 193,
                "member_id": "3",
                "title": "consequatur",
                "content": "Occaecati dicta voluptatem asperiores reiciendis est. Delectus non ut quasi culpa sit. Excepturi eos excepturi molestiae repellat. Itaque eveniet sed nesciunt quo.",
                "content_image_url": "\"http://jast.info/consequuntur-ut-quis-quo-non-ad.html\""
            },
            {
                "id": 192,
                "member_id": "10",
                "title": "id",
                "content": "Ab qui assumenda nostrum aliquid nisi quae. Qui voluptas assumenda explicabo maxime voluptas cum illo. Velit nobis perferendis vero fuga consequatur ullam sapiente. Quidem autem qui enim quis.",
                "content_image_url": "\"https://cole.com/optio-sequi-ipsum-ad.html\""
            },
            {
                "id": 191,
                "member_id": "7",
                "title": "qui",
                "content": "Sit quia sed ducimus quia. Ipsa omnis aut qui eum. Quisquam quos rem aliquid eos dolor.",
                "content_image_url": "\"http://www.franecki.org/eveniet-molestiae-molestiae-earum-id-unde-maiores-sed.html\""
            },
            {
                "id": 190,
                "member_id": "2",
                "title": "minima",
                "content": "Et tempore tempora aut quis ut dolores commodi nam. Dolorem quae maiores asperiores. Minus dolorum omnis rem non fugit quod explicabo.",
                "content_image_url": "\"http://prosacco.com/est-quibusdam-atque-sunt-provident-nisi-sed\""
            },
            {
                "id": 189,
                "member_id": "6",
                "title": "reprehenderit",
                "content": "Voluptatibus et sequi minus ex doloribus sunt enim. Provident nam in sapiente id. Est occaecati voluptatem quod harum iusto eius consequatur nam. Consequatur tempore nostrum repudiandae.",
                "content_image_url": "\"http://kirlin.com/dicta-omnis-explicabo-rerum-molestiae-esse-excepturi-iure-sapiente\""
            },
            {
                "id": 188,
                "member_id": "2",
                "title": "enim",
                "content": "Doloribus ab incidunt aperiam sed aspernatur molestiae est odit. Nihil nihil quos dolorem qui. Rerum voluptatum ad possimus ullam sed voluptas eligendi. Est sapiente vero a omnis nam.",
                "content_image_url": "\"http://raynor.com/praesentium-enim-eaque-exercitationem-dolores-dolor-inventore\""
            },
            {
                "id": 183,
                "member_id": "0",
                "title": "qui",
                "content": "Rerum consequuntur sunt possimus enim minus dolor nihil. Est est in aut doloribus. Debitis amet ea ducimus officia modi beatae sunt quos. Quia et necessitatibus qui nostrum error.",
                "content_image_url": "\"http://www.swaniawski.biz/aut-reprehenderit-dolorem-asperiores-et.html\""
            },
            {
                "id": 179,
                "member_id": "9",
                "title": "pariatur",
                "content": "Mollitia quisquam vel sunt aut eveniet consequatur sunt aut. Recusandae quo qui sequi voluptatum tempora architecto quas. Voluptas est non corrupti repellendus accusantium possimus veritatis.",
                "content_image_url": "\"https://langosh.info/rerum-officiis-ad-nulla-architecto-autem.html\""
            },
            {
                "id": 178,
                "member_id": "9",
                "title": "veritatis",
                "content": "Quibusdam dolorum qui et voluptatibus sed voluptatem et. Illo minus cupiditate impedit deleniti autem et culpa voluptate.",
                "content_image_url": "\"http://www.gerlach.com/est-id-quod-placeat-nostrum-ad\""
            },
            {
                "id": 176,
                "member_id": "1",
                "title": "dolores",
                "content": "Itaque praesentium cumque possimus ex totam accusantium. Sed sunt deleniti quae. Consequatur est dicta molestias maxime quis earum repellendus.",
                "content_image_url": "\"http://www.heaney.com/molestias-eum-voluptas-facilis-perferendis-minima-illo-aut.html\""
            },
            {
                "id": 175,
                "member_id": "7",
                "title": "minus",
                "content": "Doloribus recusandae placeat consectetur qui quisquam atque inventore autem. Nesciunt vero consequatur quia molestiae consequatur. Et distinctio excepturi ea.",
                "content_image_url": "\"http://denesik.com/\""
            }
        ]
    }
}
[失敗回應]:
  {
    'success' => false,
    'message' => '格式錯誤',
    'data' => '',
  }
```
#### 前台會員-個人文章列表
```
[API_URL]: /api/articles-list
[Method]: GET
[Header]:
  Accept application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
    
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
    "message": "成功顯示文章列表",
    "data": {
        "pagination": {
            "current_page": 1,
            "total_page": 1,
            "has_pre": false,
            "has_next": false
        },
        "article_list": [
            {
                "id": 162,
                "member_id": "4",
                "title": "unde",
                "content": "Qui consequatur eius omnis aut quia accusantium. Tempora dignissimos eveniet illum. Illum iusto ut rem ut id. Eum molestiae doloribus quo quidem doloribus quia.",
                "content_image_url": "\"http://beier.biz/voluptatem-et-ducimus-impedit-nobis-et-officia-sunt-sed.html\""
            },
            {
                "id": 153,
                "member_id": "4",
                "title": "expedita",
                "content": "Doloribus iusto vel et odit sapiente temporibus soluta et. Consequatur quia inventore qui necessitatibus. Exercitationem molestias corrupti aut nihil iusto deleniti autem aut.",
                "content_image_url": "\"http://ohara.org/dolorem-eius-eum-qui-modi-rerum\""
            },
            {
                "id": 147,
                "member_id": "4",
                "title": "aliquid",
                "content": "Quibusdam sed voluptatum quo quaerat. Sit ipsam neque cupiditate aut praesentium modi. Ex iste ut et. Nesciunt ipsum excepturi neque. Odio blanditiis blanditiis nostrum dignissimos.",
                "content_image_url": "\"http://turner.biz/est-eaque-cum-est\""
            },
            {
                "id": 146,
                "member_id": "4",
                "title": "vel",
                "content": "Dolorem et neque aut quidem nihil dolorum soluta. Cumque beatae atque excepturi molestiae. Aut tempore in modi omnis voluptas. Cupiditate dolores similique in possimus modi qui nam voluptate.",
                "content_image_url": "\"https://www.stamm.info/et-ipsa-rerum-aut-illo-odit-omnis\""
            },
            {
                "id": 139,
                "member_id": "4",
                "title": "quia",
                "content": "Atque magni cupiditate ipsam similique omnis suscipit. Reprehenderit ad suscipit perferendis officiis soluta.",
                "content_image_url": "\"http://walsh.com/voluptas-incidunt-repellat-veritatis-deleniti\""
            },
            {
                "id": 124,
                "member_id": "4",
                "title": "minima",
                "content": "Temporibus voluptas officia ipsam sit quos consequatur nulla. Aut ut quia est. Et fuga voluptatibus minima soluta provident error.",
                "content_image_url": "\"http://gulgowski.com/repudiandae-ut-facilis-ipsa-omnis-ad-sunt-in-aut.html\""
            },
            {
                "id": 93,
                "member_id": "4",
                "title": "minima",
                "content": "Qui expedita quia modi est ut aut quam. Mollitia dolores occaecati doloremque sit reprehenderit ullam.",
                "content_image_url": "\"http://www.satterfield.biz/\""
            },
            {
                "id": 51,
                "member_id": "4",
                "title": "pariatur",
                "content": "Distinctio aliquam recusandae nulla non a voluptatem officia. Repellat accusantium id qui. Dolorum ut quaerat quia omnis.",
                "content_image_url": "\"http://www.ratke.com/et-sunt-voluptatem-sint-molestiae-dicta\""
            },
            {
                "id": 42,
                "member_id": "4",
                "title": "eveniet",
                "content": "Vitae consequatur natus consequuntur velit soluta. Ut eum reprehenderit non autem officiis molestias. Porro nostrum sed qui voluptates repellat et illo facilis.",
                "content_image_url": "\"http://www.lueilwitz.com/minima-et-hic-quidem-amet-sed-inventore.html\""
            },
            {
                "id": 31,
                "member_id": "4",
                "title": "mollitia",
                "content": "Cum nostrum dolor nemo rerum. Voluptatem ex unde ut aut et. Mollitia sed facilis officiis saepe sed voluptatem beatae voluptatem. Aut qui sit corporis officiis.",
                "content_image_url": "\"http://klocko.org/\""
            },
            {
                "id": 12,
                "member_id": "4",
                "title": "facilis",
                "content": "Autem porro ab laboriosam. Dolorum expedita iusto ab corporis.",
                "content_image_url": "\"https://boehm.com/harum-maxime-atque-non-occaecati-temporibus.html\""
            },
            {
                "id": 11,
                "member_id": "4",
                "title": "et",
                "content": "Corporis excepturi ut inventore blanditiis odit ducimus ipsum. Saepe error molestias est ut corrupti aut tenetur. Rerum non et quo repudiandae quo est sunt unde.",
                "content_image_url": "\"https://frami.com/velit-illum-consequatur-nostrum-aut.html\""
            },
            {
                "id": 9,
                "member_id": "4",
                "title": "ullam",
                "content": "Quia voluptas dolores asperiores ea consequatur quisquam. Ad est in molestiae dolores.",
                "content_image_url": "\"http://franecki.biz/\""
            }
        ]
    }
}
[失敗回應]:
  {
    'success' => false,
    'message' => '格式錯誤',
    'data' => '',
  }
```
#### 前台會員-個人文章細節
```
[API_URL]: /api/article-detail/{articleId}
[Method]: GET
[Header]:
  Accept application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
    articleId : 就是文章的article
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
    "message": "成功顯示會員詳細資訊",
    "data": {
        "username": "clifford30",
        "title": "consectetur",
        "content": "Sit sed quo velit porro ut. Aliquid eius aliquam dignissimos est dolore dolor. Rerum et est mollitia assumenda.",
        "content_image_url": "\"http://wisoky.biz/\"",
        "is_active": 0
    }
}
[失敗回應]:
  {
    'success' => false,
    'message' => '格式錯誤',
    'data' => '',
  }
  {
    "success": true,
    "message": "查無此會員或文章",
    "data": ""
}
```
#### 前台會員-新增個人文章
```
[API_URL]: /api/create-article
[Method]: POST
[Header]:
  Accept application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
    title: '123456',
    content: '1234455',
    content_image_url: ''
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
    "message": "新增文章成功",
    "data": ""
}
[失敗回應]:
  {
    
  }
```
#### 前台會員-修改個人文章
```
[API_URL]: /api/update-article/{articleId}
[Method]: POST
[Header]:
  Accept application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
    title: '123456',
    content: '1234455',
    content_image_url: '',
    is_active: 1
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
    "message": "更新文章成功",
    "data": ""
}
[失敗回應]:
  {
    
  }
```
#### 前台會員-刪除個人文章
```
[API_URL]: /api/delete-article/{articleId}
[Method]: POST
[Header]:
  Accept application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
    title: '123456',
    content: '1234455',
    content_image_url: ''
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
    "message": "刪除文章成功",
    "data": ""
}
[失敗回應]:
  {
    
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
#### 後台使用者-新增後台使用者
```
[API_URL]: /api/create-systemuser
[Method]: POST
[Header]:
  Accept: application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {

  }

[成功回應]:
  {
    "success" => true,
    "message" => "新增後台使用者成功",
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
    "message" => "新增後台使用者失敗",
    "data":
  }
```
#### 後台使用者-後台使用者列表
```
[API_URL]: /api/get-systemusers-list
[Method]: GET
[Header]:
  Accept: application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {

  }

[成功回應]:
  {
    "success": true,
    "message": "成功顯示會員列表",
    "data": {
        "pagination": {
            "current_page": 1,
            "total_page": 1,
            "has_pre": false,
            "has_next": false
        },
        "member_list": [
            {
                "id": 6,
                "eip_member_id": "S123456789",
                "username": "test",
                "group": "Root",
                "main_menu_id": "[\"1\", \"2\", \"3\"]",
                "sub_menu_id": "[\"1\", \"2\", \"3\", \"4\", \"5\", \"6\", \"7\", \"8\", \"9\", \"10\", \"11\", \"12\", \"13\", \"14\", \"15\"]",
                "functions": "[\"1\", \"2\", \"3\", \"4\", \"5\", \"6\", \"7\", \"8\", \"9\", \"10\", \"11\", \"12\", \"13\", \"14\", \"15\", \"16\", \"17\", \"18\", \"19\", \"20\", \"21\", \"22\", \"23\"]"
            },
            {
                "id": 5,
                "eip_member_id": "b195740560",
                "username": "admin",
                "group": "Root",
                "main_menu_id": "[\"1\", \"2\", \"3\"]",
                "sub_menu_id": "[\"1\", \"2\", \"3\", \"4\", \"5\", \"6\", \"7\", \"8\", \"9\", \"10\", \"11\", \"12\", \"13\", \"14\", \"15\"]",
                "functions": "[\"1\", \"2\", \"3\", \"4\", \"5\", \"6\", \"7\", \"8\", \"9\", \"10\", \"11\", \"12\", \"13\", \"14\", \"15\", \"16\", \"17\", \"18\", \"19\", \"20\", \"21\", \"22\", \"23\"]"
            },
            {
                "id": 4,
                "eip_member_id": "j169377540",
                "username": "cullen.schoen",
                "group": "7teaCustomerServiceAllStores",
                "main_menu_id": "[\"2\", \"3\"]",
                "sub_menu_id": "[\"7\", \"10\"]",
                "functions": "[\"2\", \"3\", \"4\", \"5\", \"6\", \"7\", \"8\", \"9\", \"10\", \"11\", \"13\", \"14\", \"15\", \"16\", \"17\", \"19\", \"20\", \"21\", \"22\", \"23\"]"
            },
            {
                "id": 3,
                "eip_member_id": "x350757593",
                "username": "aryanna33",
                "group": "7teaBrand",
                "main_menu_id": "[]",
                "sub_menu_id": "[\"2\", \"5\", \"10\", \"13\", \"14\"]",
                "functions": "[\"1\", \"2\", \"4\", \"5\", \"8\", \"9\", \"10\", \"11\", \"13\", \"14\", \"15\", \"17\", \"19\", \"22\", \"23\"]"
            },
            {
                "id": 2,
                "eip_member_id": "e205307675",
                "username": "streich.doug",
                "group": "ParentCompanyMarketing",
                "main_menu_id": "[\"1\"]",
                "sub_menu_id": "[\"2\", \"4\", \"5\", \"10\", \"11\", \"12\", \"15\"]",
                "functions": "[\"1\", \"2\", \"3\", \"4\", \"5\", \"7\", \"14\", \"15\", \"16\", \"17\", \"18\", \"19\", \"20\", \"21\", \"22\", \"23\"]"
            },
            {
                "id": 1,
                "eip_member_id": "u102578689",
                "username": "pbarrows",
                "group": "ParentCompanyManager",
                "main_menu_id": "[\"3\"]",
                "sub_menu_id": "[\"6\"]",
                "functions": "[\"1\", \"2\", \"3\", \"4\", \"6\", \"7\", \"8\", \"9\", \"10\", \"11\", \"12\", \"16\", \"17\", \"19\", \"20\", \"21\", \"22\", \"23\"]"
            }
        ]
    }
}
[失敗回應]:
  {
    'success' => false,
    'message' => 'The data format is invalid.',
    'data' => '',
  }
  {
    "success" => false,
    "message" => "格式錯誤",
    "data":
  }
```
#### 後台使用者-後台使用者細節
```
[API_URL]: /api/get-systemusers-list
[Method]: GET
[Header]:
  Accept: application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {

  }

[成功回應]:
  {
    "success": true,
    "message": "成功顯示會員詳細資訊",
    "data": {
        "id": 1,
        "eip_member_id": "u102578689",
        "username": "pbarrows",
        "group": "ParentCompanyManager",
        "main_menu_id": "[\"3\"]",
        "sub_menu_id": "[\"6\"]",
        "functions": "[\"1\", \"2\", \"3\", \"4\", \"6\", \"7\", \"8\", \"9\", \"10\", \"11\", \"12\", \"16\", \"17\", \"19\", \"20\", \"21\", \"22\", \"23\"]",
        "is_active": 1
    }
}
[失敗回應]:
  {
    'success' => false,
    'message' => 'The data format is invalid.',
    'data' => '',
  }
  {
    "success" => false,
    "message" => "格式錯誤",
    "data":
  }
```
#### 後台使用者-搜尋後台使用者
```
[API_URL]: /api/search-systemuser/{systemuserData}
[Method]: GET
[Header]:
  Accept: application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
      eip_member_id/username/group : pbarrows
  }

[成功回應]:
  {
    "success": true,
    "message": "成功顯示會員詳細資訊",
    "data": {
        "id": 1,
        "eip_member_id": "u102578689",
        "username": "pbarrows",
        "group": "ParentCompanyManager",
        "main_menu_id": "[\"3\"]",
        "sub_menu_id": "[\"6\"]",
        "functions": "[\"1\", \"2\", \"3\", \"4\", \"6\", \"7\", \"8\", \"9\", \"10\", \"11\", \"12\", \"16\", \"17\", \"19\", \"20\", \"21\", \"22\", \"23\"]",
        "is_active": 1
    }
}
[失敗回應]:
  {
    'success' => false,
    'message' => 'The data format is invalid.',
    'data' => '',
  }
  {
    "success" => false,
    "message" => "請輸入搜尋條件",
    "data":
  }
```
#### 後台使用者-更新後台使用者
```
[API_URL]: /api/update-systemuser-detail/{systemUserId}
[Method]: POST
[Header]:
  Accept: application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
      eip_member_id: X123456789,
      username: test123456,
      password: 123456,
      password_confirmation: 123456,
      is_active: 1
  }

[成功回應]:
  {
    "success": true,
    "message": "更新後台使用者成功",
    "data": ""
}
[失敗回應]:
  {
    'success' => false,
    'message' => 'The data format is invalid.',
    'data' => '',
  }
```
#### 後台使用者-刪除後台使用者
```
[API_URL]: /api/update-systemuser-detail/{systemUserId}
[Method]: POST
[Header]:
  Accept: application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
      systemUserId: 1
  }

[成功回應]:
  {
    "success": true,
    "message": "刪除後台使用者成功",
    "data": ""
}
[失敗回應]:
  {
    'success' => false,
    'message' => 'The data format is invalid.',
    'data' => '',
  }
```

#### 後台會員-新增個人文章
```
[API_URL]: /api/root-post-article
[Method]: POST
[Header]:
  Accept application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
    member_id: 1,
    title: '123456',
    content: '1234455',
    content_image_url: ''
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
    "message": "新增文章成功",
    "data": ""
}
[失敗回應]:
  {
    
  }
```
#### 後台會員-修改個人文章
```
[API_URL]: /api/update-article/{articleId}
[Method]: POST
[Header]:
  Accept application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
    member_id: 1,
    title: '123456',
    content: '1234455',
    content_image_url: '',
    is_active: 1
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
    "message": "更新文章成功",
    "data": ""
}
[失敗回應]:
  {
    
  }
```
#### 後台會員-刪除個人文章
```
[API_URL]: /api/delete-article/{articleId}
[Method]: POST
[Header]:
  Accept application/json (允許接受 json 格式)
  Authorization : Bearer <your-token>
[Input]:
  {
    {articleId} = 1,
    member_id: 1,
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
    "message": "刪除文章成功",
    "data": ""
}
[失敗回應]:
  {
    
  }
```