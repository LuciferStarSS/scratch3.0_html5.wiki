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
>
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

通过修改如下程序，可以让内嵌的资源，显示在角色和背景资源库页面。这样，./editor/static/asset/下的图片和声音文件，都可以全部删除了。
> var library_item_LibraryItemComponent = /*#__PURE__*/function (_React$PureComponent) {
>   library_item_inherits(LibraryItemComponent, _React$PureComponent);

>   var _super = library_item_createSuper(LibraryItemComponent);

>   function LibraryItemComponent() {
>     library_item_classCallCheck(this, LibraryItemComponent);

>     return _super.apply(this, arguments);
>   }
>   function getBuiltInAsset(url){ 
>      var id=url.substr(15);
>      id=id.substr(0,id.lastIndexOf('.'));   
>      if(id.length!=32) return;
>      var asset=oStorage.assets[id];
>      if(asset==undefined) return;    
>      let CHUNK_SIZE = 0x8000; 
>      let index = 0;
>      let length = asset.data.length;
>      let result = ''; 
>      let slice;
>      while (index < length) { 
>         slice = asset.data.subarray(index, Math.min(index + CHUNK_SIZE, length)); 
>         result +=    String.fromCharCode.apply(null, slice);
>         index += CHUNK_SIZE;
>      }
>      return  "data:"+asset.type.contentType+";base64," + btoa(result); 
>   } 

>   library_item_createClass(LibraryItemComponent, [{
>     key: "render",
>     value: function render() {
>       return this.props.featured ? /*#__PURE__*/react_default.a.createElement("div", {
>         className: classnames_default()(library_item_default.a.libraryItem, library_item_default.a.featuredItem, library_item_defineProperty({}, library_item_default.a.disabled, this.props.disabled), this.props.extensionId ? library_item_default.a.libraryItemExtension : null, this.props.hidden ? library_item_default.a.hidden : null),
>         onClick: this.props.onClick
>       }, /*#__PURE__*/react_default.a.createElement("div", {
>         className: library_item_default.a.featuredImageContainer
>       }, this.props.disabled ? /*#__PURE__*/react_default.a.createElement("div", {
>         className: library_item_default.a.comingSoonText
>       }, /*#__PURE__*/react_default.a.createElement(index_es["a" /* FormattedMessage */], {
>         defaultMessage: "Coming Soon",
>         id: "gui.extensionLibrary.comingSoon"
>       })) : null, /*#__PURE__*/react_default.a.createElement("img", {
>         className: library_item_default.a.featuredImage,
>         src: this.props.iconURL
>       })), this.props.insetIconURL ? /*#__PURE__*/react_default.a.createElement("div", {
>         className: library_item_default.a.libraryItemInsetImageContainer
>       }, /*#__PURE__*/react_default.a.createElement("img", {
>         className: library_item_default.a.libraryItemInsetImage,
>         src: this.props.insetIconURL
>       })) : null, /*#__PURE__*/react_default.a.createElement("div", {
>         className: this.props.extensionId ? classnames_default()(library_item_default.a.featuredExtensionText, library_item_default.a.featuredText) : library_item_default.a.featuredText
>       }, /*#__PURE__*/react_default.a.createElement("span", {
>         className: library_item_default.a.libraryItemName
>       }, this.props.name), /*#__PURE__*/react_default.a.createElement("br", null), /*#__PURE__*/react_default.a.createElement("span", {
>         className: library_item_default.a.featuredDescription
>       }, this.props.description)), this.props.bluetoothRequired || this.props.internetConnectionRequired || this.props.collaborator ? /*#__PURE__*/react_default.a.createElement("div", {
>         className: library_item_default.a.featuredExtensionMetadata
>       }, /*#__PURE__*/react_default.a.createElement("div", {
>         className: library_item_default.a.featuredExtensionRequirement
>       }, this.props.bluetoothRequired || this.props.internetConnectionRequired ? /*#__PURE__*/react_default.a.createElement("div", null, /*#__PURE__*/react_default.a.createElement("div", null, /*#__PURE__*/react_default.a.createElement(index_es["a" /* FormattedMessage */], {
>         defaultMessage: "Requires",
>         id: "gui.extensionLibrary.requires"
>       })), /*#__PURE__*/react_default.a.createElement("div", {
>         className: library_item_default.a.featuredExtensionMetadataDetail
>       }, this.props.bluetoothRequired ? /*#__PURE__*/react_default.a.createElement("img", {
>         src: bluetooth_default.a
>       }) : null, this.props.internetConnectionRequired ? /*#__PURE__*/react_default.a.createElement("img", {
>         src: internet_connection_default.a
>       }) : null)) : null), /*#__PURE__*/react_default.a.createElement("div", {
>         className: library_item_default.a.featuredExtensionCollaboration
>       }, this.props.collaborator ? /*#__PURE__*/react_default.a.createElement("div", null, /*#__PURE__*/react_default.a.createElement("div", null, /*#__PURE__*/react_default.a.createElement(index_es["a" /* FormattedMessage */], {
>         defaultMessage: "Collaboration with",
>         id: "gui.extensionLibrary.collaboration"
>       })), /*#__PURE__*/react_default.a.createElement("div", {
>         className: library_item_default.a.featuredExtensionMetadataDetail
>       }, this.props.collaborator)) : null)) : null) : /*#__PURE__*/react_default.a.createElement(box["a" /* default */], {
>         className: classnames_default()(library_item_default.a.libraryItem, library_item_defineProperty({}, library_item_default.a.hidden, this.props.hidden)),
>         role: "button",
>         tabIndex: "0",
>         onBlur: this.props.onBlur,
>         onClick: this.props.onClick,
>         onFocus: this.props.onFocus,
>         onKeyPress: this.props.onKeyPress,
>         onMouseEnter: this.props.showPlayButton ? null : this.props.onMouseEnter,
>         onMouseLeave: this.props.showPlayButton ? null : this.props.onMouseLeave
>       }, /*#__PURE__*/react_default.a.createElement(box["a" /* default */], {
>         className: library_item_default.a.libraryItemImageContainerWrapper
>       }, /*#__PURE__*/react_default.a.createElement(box["a" /* default */], {
>         className: library_item_default.a.libraryItemImageContainer,
>         onMouseEnter: this.props.showPlayButton ? this.props.onMouseEnter : null,
>         onMouseLeave: this.props.showPlayButton ? this.props.onMouseLeave : null
>       }, /*#__PURE__*/react_default.a.createElement("img", {
>         className: library_item_default.a.libraryItemImage,
>         src: getBuiltInAsset(this.props.iconURL)
>       }))), /*#__PURE__*/react_default.a.createElement("span", {
>         className: library_item_default.a.libraryItemName
>       }, this.props.name), this.props.showPlayButton ? /*#__PURE__*/react_default.a.createElement(containers_play_button, {
>         isPlaying: this.props.isPlaying,
>         onPlay: this.props.onPlay,
>         onStop: this.props.onStop
>       }) : null);
>     }
>   }]);

>   return LibraryItemComponent;
> }(react_default.a.PureComponent);
> /* eslint-enable react/prefer-stateless-function */

oStorage从如下获取：
Line:189875
>   function BuiltinHelper(parent) {
>     var _this;

>     _classCallCheck(this, BuiltinHelper);

>     _this = _super.call(this, parent);
>     /**
>      * In-memory storage for all built-in assets.
>      * @type {Object.<AssetType, AssetIdMap>} Maps asset type to a map of asset ID to actual assets.
>      * @typedef {Object.<string, BuiltinAssetRecord>} AssetIdMap - Maps asset ID to asset.
>      */

>     _this.assets = {};
>     BuiltinAssets.forEach(function (assetRecord) {
>       assetRecord.id = _this._store(assetRecord.type, assetRecord.format, assetRecord.data, assetRecord.id);
>     });
>     oStorage=_this;//这里导出
>     return _this;
>   }


全屏模式按钮在点击后，会导致程序崩溃。
解决方法是：取消pushState。
project-view.js
L:538

>         key: 'pushHistory',
>         value: function pushHistory(push) {
>             // Do not push history for projects without a real ID
>             if (this.state.projectId === '0') return;

>             // update URI to match mode
>             var idPath = this.state.projectId ? this.state.projectId + '/' : '';
>             var modePath = '';
>             if (!this.props.playerMode) modePath = 'editor/';
>             // fullscreen overrides editor
>             if (this.props.fullScreen) modePath = 'fullscreen/';
>             var newPath = '/projects/' + idPath + modePath;
>             if (push) {
>           //  history.pushState({}, document.title, newPath);
>             } else {
>   //          history.replaceState({}, document.title, newPath);
>             }
>         }