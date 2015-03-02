# File

## データ構造

例

```javascript
{
    "id": 34568...221,
    "absoluteURI": "/user/:userName/project/:projectName/:path",
    "owner": "kikurage",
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
```

## [GET] /user/:userName/project/:projectName/:path (Public)

### レスポンス

例

```javascript
{
    "id": 34568...221,
    "absoluteURI": "/user/:userName/project/:projectName/:path",
    "owner": "kikurage",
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
```

## [Post] /user/:userName/project/:projectName/:path (Private)

### パラメーター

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

例

```javascript
...
X-token: adhjnljfswthhk...dfjjnjjfawn
...
```

```javascript
{
    "id": 34568...221,
    "absoluteURI": "/user/:userName/project/:projectName/:path",
    "owner": "kikurage",
    "name": "js",
    "type": "folder",
    "path": "/js",
    "commentCount": 5,
    "resourceURL ": "http://~~~~~",
    "children ": {
        "index.js",
        "custom.js"
    }
```

## [Put]  /user/:userName/project/:projectName/:path (Private)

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

例

```javascript
...
X-token: adhjnljfswthhk...dfjjnjjfawn
...
```

```javascript
{
    "id": 34568...221,
    "absoluteURI": "/user/:userName/project/:projectName/:path",
    "owner": "kikurage",
    "name": "js",
    "type": "folder",
    "path": "/js",
    "commentCount": 5,
    "resourceURL": "http://~~~~~",
    "children ": {
        "index.js",
        "custom.js"
    }
```

## [Delete] /user/:userName/project/:projectName/:path (Private)

例

```javascript
...
X-token: adhjnljfswthhk...dfjjnjjfawn
...
```

```javascript
{
    "success": "delete successfully."
}
```

