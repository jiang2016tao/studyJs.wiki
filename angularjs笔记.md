# 指令  
ng-bind-html和ng-bind从字面意就可以看出来，前者可以针对html的字符串，让浏览器解析，而后者只能是字符串，浏览器是直接显示的。  
还有往往下拉框显示，需要对象的多个属性值的组合，使用例子如下：  
```html   
<ui-select-choices repeat="subSystem in subSystems | propsFilter:{subSystemName:$select.search,subSystemId:$select.search}">
         <div ng-bind-html="subSystem.subSystemName+'('+subSystem.subSystemId+')'|highlight:$select.search"style="display:inline-block;"></div>
</ui-select-choices>    
```  
# angularjs过滤器  
基础知识，参考http://www.runoob.com/angularjs/angularjs-filters.html