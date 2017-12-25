# Sandboxモード解除のための資料
## 意識すること
- どういうアプリか
- 必要なScope、理由
- どこでAPIを使ってるか
- 何故InstagramAPIじゃないとダメなのか
## 概要
### 日本語
```
ユーザの周辺区域にある他ユーザのコンテンツを地図上にマッピングすることで、より地域に密着したコミュニティを支援するツール
```
### 英語
```
Tool for facilitating community of region by displaying Instagramer's contents on map around user.
```
## Usecase
### 日本語
```
# 概要
GatherSpotはユーザの周辺区域にある他ユーザのコンテンツを地図上にマッピングすることで、より地域に密着したコミュニティを支援するツールです。
このツールは様々な人々に使って欲しいと考えています。
このツールによってユーザは自分のいる場所の近くで、誰がどんな所へ行って、どんな体験をしたかを視覚的に体験することが出来ます。
ユーザは自分の周辺にある、スポットへ赴き、そこで写真を撮影しInstagramへ投稿することによってポイントを獲得することが出来ます。
このポイントは将来的に店の割引券やギフトと交換することが出来るようにします。
このポイントによってユーザがスポットに関連する投稿を積極的に増やしていき、地域に密着したコミュニティの充実を促進します。
ポイントは同じスポットで撮影された投稿が少ないスポットへの投稿へより加算するようにします。
それによってユーザは自分の周辺地域のスポットをより広く知ることができ、より身近な存在としてユーザのコンテンツを共有することが出来ます。
我々はこのツールがよりInstagramの文化を促進することが出来るとも考えています。
# 必要なスコープ: その理由
- basic: ユーザのポイントを管理するため
- public_content: 他のユーザの投稿を地図上にマッピングするため
私たちはユーザの投稿を尊重するので投稿者、元の投稿へのリンクを地図上に表示します
# どこでAPIを使うか
- ユーザログイン時にユーザIDを基にログインする
- ユーザ周辺のスポットの投稿を取得して地図上に表示する
```
### 英語
```
# 概要
# Description
GatherSpotはユーザの周辺区域にある他ユーザのコンテンツを地図上にマッピングすることで、より地域に密着したコミュニティを支援するツールです。
'GatherSpot' is a tool for facilitating community of region by displaying Instagramer's contents on map around user.
このツールは様々な人々に使って欲しいと考えています。
We hope this tool will use everyone.
このツールによってユーザは自分のいる場所の近くで、誰がどんな所へ行って、どんな体験をしたかを視覚的に体験することが出来ます。
User can experience visually that who went what place and what experience near user by using this tool.
ユーザは自分の周辺にある、スポットへ赴き、そこで写真を撮影しInstagramへ投稿することによってポイントを獲得することが出来ます。
User get points by visiting a spot near user and taking, posting a photo to Instagram.
このポイントは将来的に店の割引券やギフトと交換することが出来るようにします。
This point can exchange for shop's coupon and gift and so on in the future.
このポイントによってユーザがスポットに関連する投稿を積極的に増やしていき、地域に密着したコミュニティの充実を促進します。
Facilitating community of region by user increasing contents related spot by the points.
ポイントは同じスポットで撮影された投稿が少ないスポットへの投稿へ、より加算するようにします。
Points is more added spot having a few contents.
それによってユーザは自分の周辺地域のスポットをより広く知ることができ、より身近な存在としてユーザのコンテンツを共有することが出来ます。
So user can know spot near user and share user's contents as more familiar things.
我々はこのツールがよりInstagramの文化を促進することが出来るとも考えています。
We think this tool can more facilitate Instagram's culture.
# 必要なスコープ: その理由
# Require scope: Using reason
- basic: ユーザのポイントを管理するため
- basic: For management of user's point.
- public_content: 他のユーザの投稿を地図上にマッピングするため
- public_content: For showing Instagramer's contents on map.
私たちはユーザの投稿を尊重するので投稿者、元の投稿へのリンクを地図上に表示します
We respect Instagramer's content so showing user's name and origin content's link on map.
# どこでAPIを使うか
# When API use
- ユーザログイン時にユーザIDを基にログインする
- Login by userId.
- ユーザ周辺のスポットの投稿を取得して地図上に表示する
- Get and show contents of spot near user.
```