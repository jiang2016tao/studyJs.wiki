项目中使用的同步js框架async<https://github.com/caolan/async>  
疑惑：  
同样的js框架，但是使用上却有区别:  
一种是这样的：  
```js
var async = require('async');
async.waterfall([
function (callback) {
//重置模态窗口
ael.windowReSet();
callback(0);
},
function (callback) {
    /*……**/
    callback(0)
}]);  
```  
另一种是这样的：  
```js
async.waterfall([
function (callback) {
//重置模态窗口
windowReSet();
callback(null, $scope.selectedGraph);
},
function (callback) {
    /*……**/
callback(null, $scope.selectedGraph);
}]);
```  

