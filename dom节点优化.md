dom节点优化
第一次接触console.time这样来定位js代码块执行花费时间的。

    console.time('hello');
	for(var i=0;i<5000;i++){
		str += 'a';
	}
	
	oDiv.innerHTML = str;
	
	console.timeEnd('hello');
innerHTML 不要连续相加使用，可以采用零时js变量。   

    var oDiv = document.getElementById('div1');
	var str = '';
	
	console.time('hello');
	for(var i=0;i<5000;i++){
		oDiv.innerHTML += 'a';
	}
	console.timeEnd('hello');
	
	/*console.time('hello');
	for(var i=0;i<5000;i++){
		str += 'a';
	}
	
	oDiv.innerHTML = str;
	
	console.timeEnd('hello');*/
    
//chrome : dom方法要比innerHTML 性能要好

    window.onload = function(){	
        var oUl = document.getElementById('ul1');
	
	var str = '';
	
	console.time('hello');
	for(var i=0;i<5000;i++){
		var oLi = document.createElement('li');
		oUl.appendChild(oLi);
	}
	console.timeEnd('hello');
	
	
	
	console.time('hello');
	for(var i=0;i<5000;i++){
		str += '<li></li>';
	}
	
	oUl.innerHTML = str;
	console.timeEnd('hello');
	
	
};

dom节点和dom元素和文本节点：
        
   childNodes -> 元素节点、文本节点
	children -> 元素节点
	
	firstChild
	firstElementChild

jquery进行节点初始化对象，不要对同一对象多次进行$(#id)。

