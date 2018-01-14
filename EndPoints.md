# Endpoints
- '/'
  - mainPage
```
{
    "contents": [
        {
            "caption": null, 
            "imageLink": "https://scontent.cdninstagram.com/vp/fd798498cb7e83529cf65838aeb591c1/5AF924CF/t51.2885-15/s320x320/e35/25013709_1702304773160676_2010666811950891008_n.jpg", 
            "link": "https://www.instagram.com/p/Bcb57QJnK2c/", 
            "location": {
                "id": 360369503, 
                "latitude": 34.663750276574, 
                "longitude": 135.51852606798, 
                "name": "大阪情報コンピュータ専門学校"
            }, 
            "username": "gathergram3203"
        }, 
        {
            "caption": "ゲロ可愛い", 
            "imageLink": "https://scontent.cdninstagram.com/vp/ade6cef4c30601cd0ffe40b748a86a57/5AD80D25/t51.2885-15/s320x320/e35/24331821_149468235685752_4414169010879332352_n.jpg", 
            "link": "https://www.instagram.com/p/Bcbu2WAnix-/", 
            "location": {
                "id": 1032309971, 
                "latitude": 34.6779594, 
                "longitude": 135.4979939, 
                "name": "ことりカフェ心斎橋"
            }, 
            "username": "gathergram3203"
        }, 
        {
            "caption": "今日も1日頑張るぞ〜!!🔥", 
            "imageLink": "https://scontent.cdninstagram.com/vp/ca20b2219745b0ed515a1d44cf1ce6b5/5AF9F920/t51.2885-15/s320x320/e35/24332263_520956594944975_6347582898912100352_n.jpg", 
            "link": "https://www.instagram.com/p/BcbqDCCnSC7/", 
            "location": {
                "id": 360369503, 
                "latitude": 34.663750276574, 
                "longitude": 135.51852606798, 
                "name": "大阪情報コンピュータ専門学校"
            }, 
            "username": "gathergram3203"
        }, 
        {
            "caption": "みんなと開発なう!!楽しい😊", 
            "imageLink": "https://scontent.cdninstagram.com/vp/a4992dcb791269e5c71399eea364e7dd/5AECCA19/t51.2885-15/s320x320/e35/25016942_135309963824346_1591360819973586944_n.jpg", 
            "link": "https://www.instagram.com/p/BcbmcbLnZDf/", 
            "location": {
                "id": 360369503, 
                "latitude": 34.663750276574, 
                "longitude": 135.51852606798, 
                "name": "大阪情報コンピュータ専門学校"
            }, 
            "username": "gathergram3203"
        }, 
        {
            "caption": "文鳥", 
            "imageLink": "https://scontent.cdninstagram.com/vp/641032725053a8c795f9ee47a1f66d6d/5AD9553B/t51.2885-15/s320x320/e35/25006059_1650341314986599_6509659648809762816_n.jpg", 
            "link": "https://www.instagram.com/p/BcraWdoFKCW/", 
            "location": {
                "id": 1032309971, 
                "latitude": 34.6779594, 
                "longitude": 135.4979939, 
                "name": "ことりカフェ心斎橋"
            }, 
            "username": "kusatarou1111"
        }, 
        {
            "caption": "ほんとは自室", 
            "imageLink": "https://scontent.cdninstagram.com/vp/673529e9ee319499e6160ebf8e6ead03/5AF33D01/t51.2885-15/s320x320/e35/25008853_514012555636033_7164467519489572864_n.jpg", 
            "link": "https://www.instagram.com/p/BcrZ0jmlO24/", 
            "location": {
                "id": 360369503, 
                "latitude": 34.663750276574, 
                "longitude": 135.51852606798, 
                "name": "大阪情報コンピュータ専門学校"
            }, 
            "username": "kusatarou1111"
        }
    ]
}
```
- '/ranking'
  - gatherのランキング
```
{"top_users":[{"id":1,"uid":6675270868,"gather":170,"created_at":"2018-01-11T17:43:59.000Z","updated_at":"2018-01-13T18:56:37.000Z","submitted_recent_media_time":1512724856,"name":"gathergram3203"},{"id":2,"uid":6736563468,"gather":60,"created_at":"2018-01-13T18:27:53.000Z","updated_at":"2018-01-13T18:51:48.000Z","submitted_recent_media_time":1513245173,"name":"kusatarou1111"}],"user_rank":1}
```
- 'users/auth/instagram'
  - OAuthログイン
- '/user'
  - ログインユーザプロフィール
```
{"id":1,"uid":6675270868,"gather":170,"created_at":"2018-01-11T17:43:59.000Z","updated_at":"2018-01-13T18:56:37.000Z","submitted_recent_media_time":1512724856,"name":"gathergram3203"}
```
- '/user/get_gather'
  - gather入手
```
{"submitted_media_count":0,"got_gather":0}
```
- /user/gather_history
  - gather入手履歴
```
[{"id":4,"media_id":"1665093566342205663_6675270868","user_id":6675270868,"place_id":360369503,"got_gather":30,"created_at":"2018-01-11T17:44:01.000Z","updated_at":"2018-01-11T17:44:01.000Z"},{"id":3,"media_id":"1665109413546762427_6675270868","user_id":6675270868,"place_id":360369503,"got_gather":40,"created_at":"2018-01-11T17:44:01.000Z","updated_at":"2018-01-11T17:44:01.000Z"},{"id":2,"media_id":"1665130531867470974_6675270868","user_id":6675270868,"place_id":1032309971,"got_gather":50,"created_at":"2018-01-11T17:44:01.000Z","updated_at":"2018-01-11T17:44:01.000Z"},{"id":1,"media_id":"1665179247684922780_6675270868","user_id":6675270868,"place_id":360369503,"got_gather":50,"created_at":"2018-01-11T17:44:01.000Z","updated_at":"2018-01-11T17:44:01.000Z"}]
```