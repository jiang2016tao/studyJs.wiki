属性选择  
E[attr]：只使用属性名，但没有确定任何属性值；  
E[attr="value"]：指定属性名，并指定了该属性的属性值；  
E[attr~="value"]：指定属性名，并且具有属性值，此属性值是一个词列表，并且以空格隔开，其中词列表中包含了一个value词，而且等号前面的“〜”不能不写；  
E[attr^="value"]：指定了属性名，并且有属性值，属性值是以value开头的；  
E[attr$="value"]：指定了属性名，并且有属性值，而且属性值是以value结束的；  
E[attr*="value"]：指定了属性名，并且有属性值，而且属值中包含了value；  
E[attr|="value"]：指定了属性名，并且属性值是value或者以“value-”开头的值（比如说zh-cn）;  
结构性选择  
为了方便记忆和查询，把CSS的结构伪类选择器归为四类：
      1）通用子元素过滤器：E:nth-child(n)（顺序过滤）和E:nth-last-child(n)(逆序过滤)  
      2）通用子类型元素过滤器：E:nth-of-type（顺序过滤）和E:nth-last-of-type(n)(逆序过滤)  
      3）特定位置的子元素：E:first-child,E:last-child,E:first-of-type,E:last-of-type  
      4）特定状态的元素：E:root（根节点）、E:only-child（独子元素）、E:only-of-type（独子类型元素）和E:empty（孤节点）  
CSS中有如下四种伪元素选择器：

       1）first-line:为某个元素的第一行文字使用样式；

       2）first-letter:为某个元素中的文字的首字母或第一个字使用样式；
       文本选中伪类：selection,注意要在标签后用双冒号。如：p::selection

       3）before:在某个元素之前插入一些内容；

       4）after: 在某个元素之后插入一些内容；