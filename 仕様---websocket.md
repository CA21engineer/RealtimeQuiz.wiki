## 親
### ルーム入室時

- 自分以外の子の[参加者情報](#参加者情報)
- 最新の[問題情報](#問題情報)

### 回答受け取り
- 子が回答を編集する度に[回答情報](#回答情報)

## 子
### ルーム入室時

- 自分以外の子の[参加者情報](#参加者情報)
- 最新の[問題情報](#問題情報)



## Model
### 基本
- **受信 < {"Type":"data", "from":"string"}**

受信のときは`Type`と`from`がついてきます

from(Optional): AccountId(string)が入っています。

例: 誰の回答なのかなどの情報

- **送信 > data**

dataをそのまま送信


### 参加者情報
Type: `ConnectionOpened`

Data: `[{"accountId":"string", "accountName":"string"}]`

From: `None`

例: `{"ConnectionOpened":[{"accountId":"admin", "accountName":"admin_name"}]}`

### 問題情報
Type: `Quiz`

Data: `{"content":"string", "points":"int"}`

From: `None`

例: `{"Quiz":{"content":"東京タワーの高さは？", "points":10}}`

### 回答情報
Type: `Answer`

Data: `{"content":"string"}`

From:`string`

例: `{"Answer":{"content":"334?"}, "from":"child1_id"}`

