Welcome to the TaroDvaTemplate wiki!  
**注意：**
1. 依赖 `@tarojs/async-await`不能少，在`app.js`入口处引用，不然会产生`page`未注册的错误
2. `effects`和`reducers`方法不能同名，不然会循环调用
3. 子组件会生成#shadow-root影子宿主，使用百分比宽高不生效，改用 `vw vh`，或者使用
`:root {width: ; height: ; }`  
4. `@connect(({modelName}) => ({...modelName}))`中，`modelName`要和`model`文件中导出的名字相同  
