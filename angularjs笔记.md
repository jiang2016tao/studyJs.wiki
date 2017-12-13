# 指令  
指令基础知识详解参考：https://github.com/pablojim/highcharts-ng/pull/529  
ng-bind-html和ng-bind从字面意就可以看出来，前者可以针对html的字符串，让浏览器解析，而后者只能是字符串，浏览器是直接显示的。  
还有往往下拉框显示，需要对象的多个属性值的组合，使用例子如下：  
```html   
<ui-select-choices repeat="subSystem in subSystems | propsFilter:{subSystemName:$select.search,subSystemId:$select.search}">
         <div ng-bind-html="subSystem.subSystemName+'('+subSystem.subSystemId+')'|highlight:$select.search"style="display:inline-block;"></div>
</ui-select-choices>    
```  
# angularjs过滤器  
基础知识，参考http://www.runoob.com/angularjs/angularjs-filters.html  
实例代码：  
```html
<ui-select ng-model="selectSubSystem.selected" theme="select2" on-select="selectSubSystem()">
                    <ui-select-match placeholder="选择子系统">
                        {{selectSubSystem.selected.subSystemName}}({{selectSubSystem.selected.subSystemId}})
                        <i class="glyphicon glyphicon-menu-down wing"></i>
                    </ui-select-match>
                    <ui-select-choices repeat="subSystem in subSystems | propsFilter: {subSystemName: $select.search,subSystemId:$select.search}">
                        <div ng-bind-html="subSystem.subSystemName+'(' + subSystem.subSystemId + ')'"
                             style="display:inline-block;"></div>
                    </ui-select-choices>
                </ui-select>  
```  
```js  
.filter('propsFilter', function () {
    //过滤
    return function (items, props) {
        var out = [];

        if (angular.isArray(items)) {
            items.forEach(function (item) {
                var itemMatches = false;
                var keys = Object.keys(props);
                for (var i = 0; i < keys.length; i++) {
                    var prop = keys[i];
                    var text = props[prop].toLowerCase();
                    if (item[prop].toString().toLowerCase().indexOf(text) !== -1) {
                        itemMatches = true;
                        break;
                    }
                }
                if (itemMatches) {
                    out.push(item);
                }
            });
        } else {
            out = items;
        }

        return out;
    };  
```  
这里我知道propsFilter: {subSystemName: $select.search,subSystemId:$select.search}后面是跟的过滤的条件，但是item需要过滤的集合是如何传入的呢？$select.search是绑定搜索输入框的。  
点击事件传送当前被点击的对象：  
```html  
<div ng-click="showHide($event,$index)" showClick>
```  
可以通过$($event.target).closest('div')这样来获取节点