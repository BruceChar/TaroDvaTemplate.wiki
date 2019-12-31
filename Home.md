Welcome to the TaroDvaTemplate wiki!  
**注意：**
1. 依赖 `@tarojs/async-await`不能少，在`app.js`入口处引用，不然会产生`page`未注册的错误
2. `effects`和`reducers`方法不能同名，不然会循环调用
3. 子组件会生成#shadow-root影子宿主，使用百分比宽高不生效，改用 `vw vh`，或者使用
`:root {width: ; height: ; }`  
4. `@connect(({modelName}) => ({...modelName}))`中，`modelName`要和`model`文件中导出的名字相同  
5. Swiper组件嵌套ScrollView组件设置mutil-column瀑布流，无效；改用View组件自定义swiper并且不设置height属性,其他swiper-item可设置height属性，但是瀑布流item不能设置样式高度，原因暂不明确！
   ```javascript
      <View
        className='swiper'
        // style={`height: ${h}px;`} //
        onTouchStart={this.touchStart}
        onTouchMove={this.touchMove}
        onTouchEnd={this.touchEnd}
        onTouchCancel={this.touchCancel}
        onTouchForceChange={this.touchChange}
      >
        {pageIndex === 0 && <FlowlistCmp 
          items={notes}
          clickHandle={this.gotoDetail}
        />
        }
      </View>
```
6. 组件嵌套使用ScrollView渲染内部card组件，当model文件默认列表不为空时，首次渲染不会重新渲染有默认值的前几个选项  
7. 在taro中，`style`行内样式 `px`单位为实际屏幕尺寸，`rpx`单位为小程序`750rpx`宽度
8. 通过dispatch更新列表内部值域，不会使组件重新渲染，但是列表item数目变化会重新渲染  
9. redux @connect注解连接多个state域，若域中有同名字段，会导致字段更新冲突
10. taro中,map列表中的组件使用事件绑定有时存在列表项字段`not define`错误，使用 
`event={() => {this.realEvent(item.field)} }`
可解决