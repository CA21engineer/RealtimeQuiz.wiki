## 一般
`GET /ws/room/{roomId}/accountId/{accountId}`


## ライフサイクル
ルーム入室 -> 

問題出題 -> 回答受付 -> 回答審査 -> 解答発表 ~> 問題出題 -> 以下ループ


## 親
### ルーム入室時
- 子の[参加者情報](#参加者情報)受信
- 最新の[問題情報](#問題情報)受信 ※出題されていれば
- 全員の[回答情報](#回答情報)受信

### 問題出題時
- [問題情報](#問題情報)送信

### 回答受付時
- 子が回答を編集する度に[回答情報](#回答情報)受信


### 回答審査時
- 子の回答のなかで[正解とする物](#正解とする物)を選び送信

### 解答発表時
- 子全員に[正解情報](#正解情報)送信
いわゆる一斉にオープン

## 子
### ルーム入室時
- 子の[参加者情報](#参加者情報)受信 ※自分を含む
- 最新の[問題情報](#問題情報)受信 ※出題されていれば

### 問題出題時
- [問題情報](#問題情報)受信

### 回答受付時
- [回答情報](#回答情報)送信 ※締め切り前なら何度でも更新可能

### 解答発表時
- [正解情報](#正解情報)受信
// TODO 他の子の解答情報は必要？親の画面を共有すれば一応解決はする

- スコアが更新された[参加者情報](#参加者情報)受信

## その他
// TODO

自分のニックネームを変更すると全員に更新後の[参加者情報](#参加者情報)が送られる


## Model
### 基本
- **受信 < {"Type":"data", "from":"string"}**

受信のときは`Type`と`from`がついてきます

from(Optional): AccountId(string)が入っています。

例: 誰の回答なのかなどの情報


- **送信 > Data**

Dataをそのまま送信



### 参加者情報
**ReceiveOnly**

Type: `ConnectionOpened`

Data: `[{"accountId":"string", "accountName":"string", "score":"int"}]`

From: `None`

例: `{"ConnectionOpened":[{"accountId":"admin", "accountName":"admin_name", "score":10}]}`

### 問題情報
**Send & Receive**

Type: `Quiz`

Data: `{"content":"string", "points":"int"}`

From: `None`

例: `{"Quiz":{"content":"東京タワーの高さは？", "points":10}}`

### 回答情報
**Send & Receive**

Type: `Answer`

Data: `{"content":"string"}`

From:`string`

例: `{"Answer":{"content":"334?"}, "from":"child1_id"}`


### 正解とする物
**SendOnly**

Type: `CorrectAnswerAccount`

Data: `[{"accountId":"string"}]`

From:`None`

例: `{"CorrectAnswerAccount":[{"accountId":"string"}]}`


### 正解情報
**Send & Receive**

Type: `CorrectAnswer`

Data: `{"content":"string", "receivedPoints":"int"}`

From:`None`

例: `{"CorrectAnswer":{"content":"333m", "receivedPoints":0}}`

