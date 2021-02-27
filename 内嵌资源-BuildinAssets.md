scratch-gui.js



//内嵌资源源数据

Line:331907 - Line:341187

>   /* 1482 */
>   /***/ (function(module, exports, __webpack_require__){
>
>   module.exports = __webpack_require__(14)(BASE64_ENCODED_DATA);
>
>   /***/ }),
>
>   /* 1483 */
>   /***/ (function(module, exports, __webpack_require__){
>
>   module.exports = __webpack_require__(14)(BASE64_ENCODED_DATA);
>
>   /***/ }),
>
>   ...


//把内嵌资源放入DefaultAssets数组

Line:181861 - Line:189835

>   var DefaultAssets = [{
>     type: AssetType.ImageBitmap,
>     format: DataFormat.PNG,
>     id: null,
>     data: new Buffer(__webpack_require__(1213) // eslint-disable-line global-require
>     )
>   }, {
>     type: AssetType.Sound,
>     format: DataFormat.WAV,
>     id: null,
>     data: new Buffer(__webpack_require__(1214) // eslint-disable-line global-require
>     )
>   }, 
>   {...}];



//每个内嵌资源，都要生成一个ID索引，方便快速调取数据。

Line:189859

>     _this.assets = {};
>     BuiltinAssets.forEach(function (assetRecord) {
>       assetRecord.id = _this._store(assetRecord.type, assetRecord.format, assetRecord.data, assetRecord.id);
>     });


Line:189941

>     key: "_store",//存
>     value: function _store(assetType, dataFormat, data, id) {
>       if (!dataFormat) throw new Error('Data cached without specifying its format');

>       if (id !== '' && id !== null && typeof id !== 'undefined') {
>         if (this.assets.hasOwnProperty(id) && assetType.immutable) return id;
>       } else if (assetType.immutable) {
>         id = md5(data);
>       } else {
>         throw new Error('Tried to cache data without an id');
>       }

>       this.assets[id] = {
>         type: assetType,
>         format: dataFormat,
>         id: id,
>         data: data
>       };
>       return id;
>     }

>     key: "get",//取
>     value: function get(assetId) {
>       var asset = null;

>       if (this.assets.hasOwnProperty(assetId)) {
>         /** @type{BuiltinAssetRecord} */
>         var assetRecord = this.assets[assetId];
>         asset = new Asset(assetRecord.type, assetRecord.id, assetRecord.format, assetRecord.data);
>       }

>       return asset;
>     }

>     key: "load",//加载
>     value: function load(assetType, assetId) {
>       if (!this.get(assetId)) {
>         // Return null immediately so Storage can quickly move to trying the
>         // next helper.
>         return null;
>       }
>       return Promise.resolve(this.get(assetId));

**//以上是内嵌资源的初始化。**

**在加载项目时，则是通过下面这个代码加载内嵌资源的。**
>     key: "load",
>     value: function load(assetType, assetId, dataFormat) {
>       /** @type {Helper[]} */
>       var helpers = this._helpers.map(function (x) {
>         return x.helper;
>       });

>       var errors = [];
>       dataFormat = dataFormat || assetType.runtimeFormat;
>       var helperIndex = 0;
>       var helper;

>       var tryNextHelper = function tryNextHelper(err) {
>         if (err) {
>           errors.push(err);
>         }

>         helper = helpers[helperIndex++];

>         if (helper) {
>           var loading = helper.load(assetType, assetId, dataFormat);

>           if (loading === null) {
>             return tryNextHelper();
>           } // Note that other attempts may have logged errors; if this succeeds they will be suppressed.


>           return loading // TODO: maybe some types of error should prevent trying the next helper?
>           .catch(tryNextHelper);
>         } else if (errors.length > 0) {
>           // At least one thing went wrong and also we couldn't find the
>           // asset.
>           return Promise.reject(errors);
>         } // Nothing went wrong but we couldn't find the asset.


>         return Promise.resolve(null);
>       };

>       return tryNextHelper();
>     }

将DefaultAssets中内嵌的每个数据生成MD5 ID，保存进assets[ID]，并返回ID。
从资源库添加角色和背景，如果能从assets中找到，则表示直接从内嵌资源中获取，否则需要从URL地址获取。
这个是无服务器版能成功的关键。