## セグメントファイル I/F

ターゲティング配信に用いるユーザーセグメントデータは、所定の形式でファイルを配置頂くことで連携が可能です.
連携が必要なファイルは下記の 2 種類です.

- セグメントマスタ
- ユーザーリスト

### セグメントマスタ

セグメントマスタは、全てのセグメントを網羅したデータです.
例として性別および年代でのターゲティングを行う場合、セグメントマスタは下記のようになります.

| Path                    | Required | Type   | Length | Description            |
| ----------------------- | -------- | ------ | ------ | ---------------------- |
| \$.origin_id            | Yes      | String | 255    | 任意のユニーク ID      |
| \$.description          | -        | String | 255    | 任意の説明文           |
| \$.attrs                | Yes      | Array  | -      | 任意の属性リスト       |
| \$.attrs[N]             | Yes      | Object | -      | 任意の属性オブジェクト |
| \$.attrs[N].origin_id   | Yes      | String | 255    | 属性ごとにユニーク ID  |
| \$.attrs[N].description | -        | String | 255    | 属性ごとの説明文       |

```json
{
  "origin_id": "gender",
  "description": "性別",
  "attrs": [
    {
      "origin_id": "M",
      "description": "男性"
    },
    {
      "origin_id": "F",
      "description": "女性"
    }
  ]
}
{
  "origin_id": "age",
  "description": "年代",
  "attrs": [
    {
      "origin_id": "1",
      "description": "10代"
    },
    {
      "origin_id": "2",
      "description": "20代",
    },
    {
      "origin_id": "3",
      "description": "30代",
    }
  ]
}
```

実際には 1 行につき 1 つの json オブジェクトとなる必要があります.
ファイルの制約は下記のとおりです.

- \$.origin_id は全レコード（ファイル全体）につきユニークである必要があります.
- \$.attrs.origin_id は、1 レコード（行）ごとにユニークである必要があります.
- 全ての値は文字列型です. 例えば\$.attrs.origin_id に配列をセットするなどはできません.

### ユーザーリスト

ユーザーリストは、あるユーザー ID に対してセグメントを付与するための情報です.
例として 2 つのユーザー ID へ性別および年代を設定する場合、下記のようになります.

```json
{
  "id": "1111",
  "id_type": "mid",
  "attrs": [
    {
      "segment_id": "gender",
      "attr_id": "M"
    },
    {
      "segment_id": "age",
      "attr_id": "2"
    },
  ]
}
{
  "id": "2222",
  "id_type": "mid",
  "attrs": [
    {
      "segment_id": "gender",
      "attr_id": "F"
    },
    {
      "segment_id": "age",
      "attr_id": "1"
    },
  ]
}
```

実際には 1 行につき 1 つの json オブジェクトとなる必要があります.
このとき、設定内容は下記のとおりです.

- ユーザー ID: 1111 は 20 代男性
- ユーザー ID: 2222 は 10 代女性

`id_type` は下記から選択します. 基本的には `mid` を利用します.

- `mid`: 任意の ID（ハッシュ化した会員 ID 等）
- `idfa`: iOS の IDFA
- `anid`: Google Advertising ID
- `3pc`: 3rd party cookie を用いた任意の ID

ファイルの制約は下記のとおりです.

- \$.mid は全レコード（ファイル全体）につきユニークである必要があります.同一の mid が 2 つ存在する場合, より後のものが採用されます.
- \$.attrs.segment_id は 1 レコード（行）ごとにユニークである必要があります.同一の \$.attrs.segment_id が 2 つ存在する場合, より後のものが採用されます.

### ファイルの配置方法

ファイルの格納先は下記のとおりです.
json ファイルは gzip 圧縮してください.
アクセス情報は別途ご連絡します.

```
s3://[未定]/[アカウントごとに固有のID]/[日付]/[任意の文字列].json.gz
```

### 取り込み方法

S3 の PUT event を検知して、ファイルが配置された直後に取り込み処理が開始されます.
ファイルサイズにより、取り込み開始から 1-3 時間後に配信に適用される前提で設計されています.