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
第二种是使用了angularjs的，这个时候我去只用第一种方法就会报错。  
这个是在github框架官网上看到的源码例子（这里有些使用说明参考<https://caolan.github.io/async/docs.html#waterfall>）：  
```js
async.waterfall([
    function(callback) {
        callback(null, 'one', 'two');
    },
    function(arg1, arg2, callback) {
        // arg1 now equals 'one' and arg2 now equals 'two'
        callback(null, 'three');
    },
    function(arg1, callback) {
        // arg1 now equals 'three'
        callback(null, 'done');
    }
], function (err, result) {
    // result now equals 'done'
});

// Or, with named functions:
async.waterfall([
    myFirstFunction,
    mySecondFunction,
    myLastFunction,
], function (err, result) {
    // result now equals 'done'
});
function myFirstFunction(callback) {
    callback(null, 'one', 'two');
}
function mySecondFunction(arg1, arg2, callback) {
    // arg1 now equals 'one' and arg2 now equals 'two'
    callback(null, 'three');
}
function myLastFunction(arg1, callback) {
    // arg1 now equals 'three'
    callback(null, 'done');
}
```  
如果这样看来的话，第二种应该是正确的使用方式，但是第一种又怎么解释？？？
