# CAAJとは
現在ブロックチェーン上には様々なdefiプラットフォームが存在し、様々な取引が行われている。
しかしながら、それらのプラットフォームは損益計算については一切考慮しておらず取引の結果は手前勝手にいろんなフォーマットになって得ることができる。
プラットフォーム毎にデータの集計方法を用意するのは効率が悪い。
そこで、一旦中間データとして定義されたフォーマットに一律変換してそのデータを集計する仕組みを用意するのが効率的である。
その中間データの仕様をCAAJと呼ぶ

# CAAJ仕様
## フィールドについて
CAAJの各行は以下のフィールドを持つ

```
  executed_at: 取引が行われた日時
  chain: 取引が行われたチェーン。ethereum, bsc等が入る。ブロックチェーン上でなければ取引所名
  platform: 取引が行われたチェーン上のプラットフォーム、pancakeやuniswap等が入る
  application: プラットフォーム上の具体的な機能。lend, liquidity, IDO, IEO, launchpad等が入る
  transaction_id: トランザクションIDが入る、取引所の場合は取引IDが入る
  trade_uuid: 後述。
  type: 後述
  amount: 取引された数量
  token_symbol: トークンオリジナルIDテーブル上で定義される取引されたコインのシンボル。トークンオリジナルIDテーブルについては後述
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

## trade_uuidについて
CAAJではコインの動きを1行ずつ表現するが、売買等どうしても複数のコインの動きを1まとめにして表現したい場合がある。
それを実現するために1まとめとするべきコインの動きをまとめるためにtrade_uuidが存在する。
1まとめにされた行は同じuuidを持つことで1まとめにされたことを表現する。
複数行をまとめる必要がない場合でも必ずtrade_uuidはセットされる

## 解析ルールについて

各トランザクション中のコインの動きは全て[typeについて](https://github.com/ca3-caaip/senkalib/wiki/_new#type%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)で表現される。もし表現し得ない場合は、適宜typeを追加する。
上記を踏まえた上で具体的なコインの動きについてtypeでどのように表現されるか以下に説明する

### 売買の場合

売買の場合は、必ず2行以上となる


#### 例) KAVA上で単価100円で10KAVA購入

| executed_at | chain | platform | application | transaction_id | trade_uuid | type | amount | token_symbol | token_original_id | token_symbol_uuid | caaj_from | caaj_to | comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2021-10-01 13:00:00 | kava | kava | swap | 0x000000001 | a302095c-eab1-d1ec-cf0f-92649ccb5710 | get | 10.00 | kava | kava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | xxxxxxx | zzzzzzz | NA |
| 2021-10-01 13:00:00 | kava | kava | swap | 0x000000001 | a302095c-eab1-d1ec-cf0f-92649ccb5710 | lose | 1000.00 | jpy | jpy | 358f241f-7d76-8ea8-acaa-fb297ac84be7 | zzzzzzz | xxxxxxx | NA |

### 貸付の場合
いわゆるレンディングで貸付ただけでなく、ステーキングに入れた場合もこれに含まれる

#### 例) KAVA上で3KAVA貸出

| executed_at | chain | platform | application | transaction_id | trade_uuid | type | amount | token_symbol | token_original_id | token_symbol_uuid | caaj_from | caaj_to | comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2021-10-03 13:00:00 | kava | kava | lend | 0x000000003 | 492994be-1f5e-1259-9ce7-7cc569a48588 | deposit | 3.00 | kava | kava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | xxxxxxx | zzzzzzz | NA |

もしこの時に、compoudでいうcETHみたいな貸付に紐づくトークンを得た場合は

| executed_at | chain | platform | application | transaction_id | trade_uuid | type | amount | token_symbol | token_original_id | token_symbol_uuid | caaj_from | caaj_to | comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2021-10-03 13:00:00 | kava | kava | lend | 0x000000003 | 488aa814-1bbd-2783-43fe-f1b4c655a5f8 | deposit | 3.00 | kava | kava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | xxxxxxx | zzzzzzz | NA |
| 2021-10-03 13:00:00 | kava | kava | lend | 0x000000003 | 488aa814-1bbd-2783-43fe-f1b4c655a5f8 | get_bonds | 0.12 |  | ckava | None | zzzzzzz | xxxxxxx | NA |

### 引出の場合
引出しをしたトランザクションデータ中では元本と利息が区別されず数量が保存されている場合がある。一方で元本と利息が区別されている場合もあり、それぞれのケースについて記載する


#### 例) KAVA上で3KAVA貸出解除して1KAVA利息取得。元本と利息が区別できない場合
CAAJプラグイン側では元本の数量を把握することを諦めている。従ってCAAJを使う側で数量の管理を行い元本と利息の計算を行う必要がある。

貸付に紐付くトークン(債権トークン)がない場合

| executed_at | chain | platform | application | transaction_id | trade_uuid | type | amount | token_symbol | token_original_id | token_symbol_uuid | caaj_from | caaj_to | comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2021-10-04 13:00:00 | kava | kava | lend | 0x000000004 | c920065c-eb06-f332-585d-ebad05a09083 | withdraw | 4.00 | kava | kava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | zzzzzzz | xxxxxxx | NA |

貸付に紐付くトークン(債権トークン)がある場合

| executed_at | chain | platform | application | transaction_id | trade_uuid | type | amount | token_symbol | token_original_id | token_symbol_uuid | caaj_from | caaj_to | comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2021-10-04 13:00:00 | kava | kava | lend | 0x000000004 | c920065c-eb06-f332-585d-ebad05a09083 | withdraw | 4.00 | kava | kava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | zzzzzzz | xxxxxxx | NA |
| 2021-10-04 13:00:00 | kava | kava | lend | 0x000000004 | c920065c-eb06-f332-585d-ebad05a09083 | lose_bonds | 0.12 |  | ckava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | zzzzzzz | xxxxxxx | NA |

#### 例) KAVA上で3KAVA貸出解除して1KAVA利息取得。元本と利息が区別できる場合

貸付に紐付くトークン(債権トークン)がない場合

| executed_at | chain | platform | application | transaction_id | trade_uuid | type | amount | token_symbol | token_original_id | token_symbol_uuid | caaj_from | caaj_to | comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2021-10-04 13:00:00 | kava | kava | lend | 0x000000004 | c920065c-eb06-f332-585d-ebad05a09083 | withdraw | 3.00 | kava | kava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | zzzzzzz | xxxxxxx | NA |
| 2021-10-04 13:00:00 | kava | kava | lend | 0x000000004 | c920065c-eb06-f332-585d-ebad05a09083 | get | 1.00 | kava | kava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | zzzzzzz | xxxxxxx | NA |

貸付に紐付くトークン(債権トークン)がある場合

| executed_at | chain | platform | application | transaction_id | trade_uuid | type | amount | token_symbol | token_original_id | token_symbol_uuid | caaj_from | caaj_to | comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2021-10-04 13:00:00 | kava | kava | lend | 0x000000004 | c920065c-eb06-f332-585d-ebad05a09083 | withdraw | 3.00 | kava | kava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | zzzzzzz | xxxxxxx | NA |
| 2021-10-04 13:00:00 | kava | kava | lend | 0x000000004 | c920065c-eb06-f332-585d-ebad05a09083 | get | 1.00 | kava | kava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | zzzzzzz | xxxxxxx | NA |
| 2021-10-04 13:00:00 | kava | kava | lend | 0x000000004 | c920065c-eb06-f332-585d-ebad05a09083 | lose_bonds | 0.12 |  | ckava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | zzzzzzz | xxxxxxx | NA |

### 借入の場合

例) KAVA上で4KAVA借入した

| executed_at | chain | platform | application | transaction_id | trade_uuid | type | amount | token_symbol | token_original_id | token_symbol_uuid | caaj_from | caaj_to | comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2021-10-12 14:00:00 | kava | kava | lend | 0x000000013 | 7fabcdd9-8eb5-14ca-736a-e7d6631c15ef | borrow | 4.00 | kava | kava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | xxxxxxx | zzzzzzz | NA |


### 返済の場合

例) KAVA上で7KAVA返済した

| executed_at | chain | platform | application | transaction_id | trade_uuid | type | amount | token_symbol | token_original_id | token_symbol_uuid | caaj_from | caaj_to | comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022-10-12 14:00:00 | kava | kava | lend | 0x000000027 | 443fd530-17f3-a637-8317-442087a605ad | repay | 7.00 | kava | kava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | xxxxxxx | zzzzzzz | NA |


### 流動性供給入れた場合

例) KAVA上で10KAVAと10HARD流動性供給して1LP受け取った


| executed_at | chain | platform | application | transaction_id | trade_uuid | type | amount | token_symbol | token_original_id | token_symbol_uuid | caaj_from | caaj_to | comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022-10-12 14:00:00 | kava | kava | liquidity | 0x000000027 | 190b718f-3275-5c09-8014-d45ea953dbfd | deposit | 10.00 | kava | kava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | xxxxxxx | zzzzzzz | NA |
| 2022-10-12 14:00:00 | kava | kava | liquidity | 0x000000027 | 190b718f-3275-5c09-8014-d45ea953dbfd | deposit | 10.00 | hard | hard | 88050475-ef76-03f7-f02d-658f5ccd7ab6 | xxxxxxx | zzzzzzz | NA |
| 2022-10-12 14:00:00 | kava | kava | liquidity | 0x000000027 | 190b718f-3275-5c09-8014-d45ea953dbfd | get_bonds | 1 |  | pool-45673354545 | None | zzzzzzz | xxxxxxx | NA |

### 流動性供給出した場合

例) KAVA上で1LP流動性供給解除して11KAVAと9HARD戻ってきた

| executed_at | chain | platform | application | transaction_id | trade_uuid | type | amount | token_symbol | token_original_id | token_symbol_uuid | caaj_from | caaj_to | comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022-10-12 14:00:00 | kava | kava | liquidity | 0x000000031 | 35ad0e14-68f3-57cf-3cc9-e45068b1fedc | withdraw | 11.00 | kava | kava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | zzzzzzz | xxxxxxx | NA |
| 2022-10-12 14:00:00 | kava | kava | liquidity | 0x000000031 | 35ad0e14-68f3-57cf-3cc9-e45068b1fedc | withdraw | 9.00 | hard | hard | 88050475-ef76-03f7-f02d-658f5ccd7ab6 | zzzzzzz | xxxxxxx | NA |
| 2022-10-12 14:00:00 | kava | kava | liquidity | 0x000000031 | 35ad0e14-68f3-57cf-3cc9-e45068b1fedc | lose_bonds | 1 |  | pool-45673354545 | None | xxxxxxx | zzzzzzz | NA |

### 報酬を得た場合

例）KAVA上で5KAVAステーキング報酬を得た

| executed_at | chain | platform | application | transaction_id | trade_uuid | type | amount | token_symbol | token_original_id | token_symbol_uuid | caaj_from | caaj_to | comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022-10-12 14:00:00 | kava | kava | staking | 0x000000029 | 177c6060-007f-8c16-c895-4e40894e24de | get | 5.0 | kava | kava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | xxxxxxx | zzzzzzz | NA |

### 入金した場合

例）KAVA上で7KAVA入金された

| executed_at | chain | platform | application | transaction_id | trade_uuid | type | amount | token_symbol | token_original_id | token_symbol_uuid | caaj_from | caaj_to | comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022-10-12 15:00:00 | kava | kava | kava | 0x000000028 | 71135723-e7d2-0ff6-0c3e-f6f3f145fdea | receive | 7.00 | kava | kava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | xxxxxxx | zzzzzzz | NA |

### 出金した場合

例）KAVA上で7KAVA出金した

| executed_at | chain | platform | application | transaction_id | trade_uuid | type | amount | token_symbol | token_original_id | token_symbol_uuid | caaj_from | caaj_to | comment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022-10-12 16:00:00 | kava | kava | kava | 0x000000029 | 1143b9bc-aa8d-c8a2-c6b1-c84a9ea18663 | send | 7.00 | kava | kava | 1f3cc5f9-8f17-312f-d49a-0553b1a97363 | xxxxxxx | zzzzzzz | NA |


## トークンオリジナルIDテーブル
https://github.com/ca3-caaip/token_original_id

トークンオリジナルIDテーブルは以下のパラメータを持つ
- symbol_uuid: chainと組み合わせずともコインを一意に特定するための独自に付与したuuid
- symbol: 対象としているコインのシンボル
- description: 対象としているコインの説明
- chain: 対象としているコインが流通しているブロックチェーン
- original_id: コントラクトアドレス等のchainと組み合わせて対象としているコインを一意に特定できる識別子

解析の際にトークンオリジナルIDテーブルに既に登録されているコインであればトークンオリジナルIDに記載しているデータを元に、CAAJのtoken_symbolフィールドにはsymbolを,CAAAJのtoken_symbol_uuidフィールドにはsymbol_uuidをセットする