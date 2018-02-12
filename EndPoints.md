# Endpoints
- '/'
  - mainPage
```
{
    "contents": [
         {
            "media": {
                "caption": "おっぱい焼き", 
                "created_at": "2018-02-09T11:17:47.000Z", 
                "got_gather": 50, 
                "id": 1, 
                "image_link": "https://scontent.cdninstagram.com/vp/fe297eca684f304188e39d494f59f53d/5B197925/t51.2885-15/s320x320/e35/27578395_158604938130830_5182067008300122112_n.jpg", 
                "latitude": 34.6666, 
                "link": "https://www.instagram.com/p/Be3grqYFXjt/", 
                "longitude": 135.504, 
                "media_id": "1708978321537464557_6736563468", 
                "name": null, 
                "place_id": 1783115002003005, 
                "updated_at": "2018-02-09T11:17:47.000Z", 
                "user_id": 6736563468, 
                "username": "kusatarou1111"
            },
          "gnavi": {くっそ長い}
        }, {...}
    ],
    "is_production": true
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
- '/users/auth/instagram'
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