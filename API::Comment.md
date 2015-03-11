## データ構造

```javascript
{
  "id": "8399203...02940",
  "uri": "/comment/8399203...02940",
  "owner": "Kikurage",
  "text": "コメント本文です。",
  "created": "2015/01/02 12:34", //投稿時刻を表す文字列
  "target": "/Kikurage/project/my_project/js/index.js", //コメント対象のFileのURI
  "range": {  //対象範囲。ファイル全体を対象とする場合このプロパティは存在しない。
    "from": 5,
    "to": 10
  }
}
```



## `GET    /user/:userName/comment`

ユーザーが投稿したコメント一覧を取得する



## `GET    /user/:userName/project/:projectName/comment`

プロジェクトに対するコメント一覧を取得する



## `POST  /user/:userName/project/:projectName/comment`

プロジェクトに対してコメントを投稿する



## `GET    /user/:userName/project/:projectName/:path/comment`

ファイルに対するコメント一覧を取得する



## `POST  /user/:userName/project/:projectName/:path/comment`

ファイルに対してコメントを投稿する



## `GET    /comment/:commentId`

コメントを取得する


## `PATCH  /comment/:commentId`

コメントを編集する



## `DELETE /comment/:commentId`

コメントを削除する