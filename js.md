js编码问题  
encodeURIComponent使用：http://www.w3school.com.cn/jsref/jsref_encodeURIComponent.asp  
decodeURIComponent使用：http://www.w3school.com.cn/jsref/jsref_decodeURIComponent.asp  
js面向对象之公有、私有、静态属性和方法详解:http://www.jb51.net/article/64278.htm  
# ES6
```js
const {
  state = {}, //rootState
  plugins = [], // 插件
  strict = false //是否严格模式
   } = options
```
上面的js语法分析，说白了其实就是一个赋值的逻辑。在options对象中如果存在属性state的对象，那么state就是被覆盖，取后面的数据；反之如果没有那么就是前面大括号里的默认值了。其实这就是一次性定义了多个变量。  
在js文件中，到处模块，如果要到处多个使用export ,使用export default默认是一个文件只导出一个。  
# 移动端触屏触发事件  
https://www.cnblogs.com/susanws/p/5717811.html  
## 触发屏幕和点击事件依次的顺序：touchstart,touchmove,touchend,click  
## 让软键盘出现search按钮的使用方式  
```html
<form @keydown.enter="searchGraph()">
                            <input type="search" class="search-input" :style="'width:'+inputSearchWidth" placeholder="图形名称 / 指标ID" v-model="searchText" @focus="searchInputFocus()" @blur="searchInputBlur()"/>
                            <i class="wbk-ground-img-Search_Dft" @click="searchGraph()"></i>
                        </form>
```
将input的type设置为search，并且要放在form标签里面。