FileLoader.js は、Browser, Worker, Node.js, NW.js, Electron で利用できるローカル/リモートのファイルの読み込みと変換機能を提供します。


FileLoader.loadXxx は、URLを読み込み、String/JSON/Blob/ArrayBuffer を取得します。

```js
// load resource
FileLoader.loadString(URLString, function(string) { ... });
FileLoader.loadJSON(URLString, function(json) { ... });
FileLoader.loadBlob(URLString, function(blob) { ... });
FileLoader.loadArrayBuffer(URLString, function(arrayBuffer) { ... });
```

FileLoader.toArrayBuffer は、様々な型のデータをバイナリデータ(ArrayBuffer)に変換します。

```js
var resource = BlobURLString/URLString/Blob/File/TypedArray/ArrayBuffer

FileLoader.toArrayBuffer(resource, function(arrayBuffer) { ... });
```


| FileLoader API             | input                | output                |
|----------------------------|----------------------|-----------------------|
| FileLoader.loadString      | URLString            | String                |
| FileLoader.loadJSON        | URLString            | JSON                  |
| FileLoader.loadBlob        | URLString            | Blob                  |
| FileLoader.loadArrayBuffer | URLString            | ArrayBuffer           |
| FileLoader.toArrayBuffer   | URLString, BlobURLString, <br> Blob, File, <br> TypedArray, ArrayBuffer | ArrayBuffer |


