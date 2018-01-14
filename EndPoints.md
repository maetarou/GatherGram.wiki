# Endpoints
- '/'
  - mainPage
```
{
    "contents": [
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
        }
    ]
}
```
- '/ranking'
  - gatherのランキング
```
{
    "top_users": [
        {
            "created_at": "2018-01-11T17:43:59.000Z", 
            "gather": 170, 
            "id": 1, 
            "name": "gathergram3203", 
            "submitted_recent_media_time": 1512724856, 
            "uid": 6675270868, 
            "updated_at": "2018-01-13T18:56:37.000Z"
        }, 
        {
            "created_at": "2018-01-13T18:27:53.000Z", 
            "gather": 60, 
            "id": 2, 
            "name": "kusatarou1111", 
            "submitted_recent_media_time": 1513245173, 
            "uid": 6736563468, 
            "updated_at": "2018-01-13T18:51:48.000Z"
        }
    ], 
    "user_rank": 1
}
```
- '\users/auth/instagram'
  - OAuthログイン
- '/user'
  - ログインユーザプロフィール
```
{
    "created_at": "2018-01-11T17:43:59.000Z", 
    "gather": 170, 
    "id": 1, 
    "name": "gathergram3203", 
    "submitted_recent_media_time": 1512724856, 
    "uid": 6675270868, 
    "updated_at": "2018-01-13T18:56:37.000Z"
}
```
- '/user/get_gather'
  - gather入手
```
{
    "got_gather": 0, 
    "submitted_media_count": 0
}
```
- /user/gather_history
  - gather入手履歴
```
[
    {
        "created_at": "2018-01-11T17:44:01.000Z", 
        "got_gather": 30, 
        "id": 4, 
        "media_id": "1665093566342205663_6675270868", 
        "place_id": 360369503, 
        "updated_at": "2018-01-11T17:44:01.000Z", 
        "user_id": 6675270868
    }, 
    {
        "created_at": "2018-01-11T17:44:01.000Z", 
        "got_gather": 40, 
        "id": 3, 
        "media_id": "1665109413546762427_6675270868", 
        "place_id": 360369503, 
        "updated_at": "2018-01-11T17:44:01.000Z", 
        "user_id": 6675270868
    }
]
```