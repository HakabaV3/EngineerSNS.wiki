# File

## データ構造

```javascript
{
    "id": "34568...221",
    "absoluteURI": "/user/Kikurage/project/My%2fProject/js",
    "owner": "Kikurage",
    "name": "js",
    "type": "folder",
    "path": "/js",
    "commentCount": 5,

    /**
     * 実際のリソースのURL。このURLにアクセスした場合、
     * ファイルならそのファイルを、フォルダの場合はzipを返す
     */
    "resourceURL": "http://~~~~~", 

    "children ": {
        "index.js",
        "custom.js"
    }
}
```

##`GET    /user/:userName/project/:projectName/:path`

ファイル・フォルダの情報を取得する。

### レスポンス

```javascript

{
    "success": {
        "id": "34568...221",
        "absoluteURI": "/user/Kikurage/project/My%2fProject/js",
        "owner": "Kikurage",
        "name": "js",
        "type": "folder",
        "path": "/js",
        "commentCount": 5,
        "resourceURL": "http://~~~~~",
        "children ": {
            "index.js",
            "custom.js"
        }
    }
}
```

## `POST    /user/kikurage/project/my_project/js`

ファイル・フォルダを作成する。

パラメータで作成するオブジェクトの種類を指定する。

### パラメーター

#### request parameter

|name|type|description|
|---|---|---|
|type|"file" or "folder"|作成するオブジェクトの種類。デフォルトは `"file"`。|

#### request header

```javascript
...
X-token: adhjnljfswthhk...dfjjnjjfawn
...
```

#### request body

```
// バイナリデータ
```

### レスポンス

#### response header

```javascript
...
X-token: adhjnljfswthhk...dfjjnjjfawn
...
```

#### response body

```javascript
{
    "success": {
        "id": "34568...221",
        "absoluteURI": "/user/Kikurage/project/My%2fProject/js",
        "owner": "Kikurage",
        "name": "js",
        "type": "folder",
        "path": "/js",
        "commentCount": 5,
        "resourceURL ": "http://~~~~~",
        "children ": {
            "index.js",
            "custom.js"
        }
    }
```

## `PUT    /user/:userName/project/:projectName/:path`

ファイルを置き換える。

フォルダが子要素を持っている場合、このAPIは使えない。
ただし、forceオプションを指定することで、強制的にフォルダを置換することができる。

### パラメータ

#### request parameter

|name|type|description|
|---|---|---|
|force|0 or 1|1の場合、フォルダを強制的に置換する。|

#### request header

```javascript
...
X-token: adhjnljfswthhk...dfjjnjjfawn
...
```

#### request body

```
// バイナリデータ
```

### レスポンス

#### response header

```javascript
...
X-token: adhjnljfswthhk...dfjjnjjfawn
...
```

#### response body

```javascript
{
    "success": {
        "id": "34568...221",
        "absoluteURI": "/user/Kikurage/project/My%2fProject/js",
        "owner": "Kikurage",
        "name": "js",
        "type": "folder",
        "path": "/js",
        "commentCount": 5,
        "resourceURL": "http://~~~~~",
        "children ": {
            "index.js",
            "custom.js"
        }
    }
}
```

## `DELETE    /user/:userName/project/:projectName/:path`

ファイル・フォルダを削除する。

フォルダが子要素を持っている場合、このAPIは使用できない。
ただし、forceオプションを指定することで、強制的にフォルダを削除することができる。

### パラメータ

#### request parameter

|name|type|description|
|---|---|---|
|force|0 or 1|1の場合、フォルダを強制的に削除する。|

#### request header

```javascript
...
X-token: adhjnljfswthhk...dfjjnjjfawn
...
```

### レスポンス

#### response header

```javascript
...
X-token: adhjnljfswthhk...dfjjnjjfawn
...
```

#### response body

```javascript
{
    "success": "delete successfully."
}
```

