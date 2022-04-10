# CAAJ仕様
## フィールドについて
CAAJの各行は以下のフィールドを持つ

```
  executed_at: 取引が行われた日時
  chain: 取引が行われたチェーン。ethereum, bsc等が入る。ブロックチェーン上でなければ取引所
  platform: 取引が行われたチェーン上のプラットフォーム、pancakeやuniswap等が入る
  application: プラットフォーム上の具体的な機能。lend, liquidity, IDO, IEO, launchpad等が入る
  transaction_id: トランザクションIDや取引IDが入る
  trade_uuid: 後述
  type: 後述
  amount: 取引された数量
  token_symbol: 取引されたコインのシンボル
  token_original_id: コインのコントラクトアドレス等、コインを一意に特定する情報
  token_symbol_uuid: トークンオリジナルIDテーブル上で定義されるuuid。トークンオリジナルIDテーブルについては後述
  caaj_from: コインの移動元
  caaj_to: コインの移動先
  comment: コメント
```


## typeについて

typeは現在下記のtypeが定義されている

`get`

なんらかコインを得た場合に使われる

`lose`

なんらかコインを失った場合に使われる

`get_bonds`

なんらかに紐づく権利を得た際に使われる

`lose_bonds`

なんらかに紐づく権利を失った際に使われる

`receive`

コインを送られた時に使われる。 ウォレットに入出するコインの数量だけに着目すると `get` と同じに見えるが、便利のために `get` と分ける。もしプラグインが `get` なのか `receive` なのか判別つかない場合は `get` を使う。

`send`

コインを送った時に使われる。ウォレットに入出するコインの数量だけに着目すると `lose` と同じに見えるが、便利のために `lose` と分ける。もしプラグインが `lose` なのか `send` なのか判別つかない場合は `lose` を使う。

`deposit`

なんらかに貸付た際に使われる

`withdraw`

なんらかに貸付ていたものを引出した際に使われる。

`borrow`

なんらかから借り入れた際に使われる

`repay`

なんらかから借り入れたものを返済した際に使われる

## 仕訳ルールについて

各トランザクション中のコインの動きは全て[typeについて](https://github.com/ca3-caaip/senkalib/wiki/_new#type%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)で表現される。もし表現し得ない場合は、適宜typeを追加する。
上記を踏まえた上で具体的なコインの動きについてtypeでどのように表現されるか以下に説明する

### 売買の場合

売買の場合は、必ず2行以上となる



