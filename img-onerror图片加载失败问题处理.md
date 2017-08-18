当通过ajac请求来获取图片时，但是图片不存在需要给用户一个默认的图片。  
onerror事件是img在加载图片失败时会触发的函数。  
注意在图片标签img默认需要给src一个存在的图片，否则第一次进去就会有问题，会影响后面的。  

     <img id="user_img" src="/img/svg/Avertar_Dft.svg" alt="" onerror="this.onerror=null;javascript:alert('111');this.src='/ims_smart_web/img/svg/Avertar_Dft.svg';document.getElementById('ims-userdd').setAttribute('class','')"  style="height: 35px;width: 35px;border-radius: 17px;margin-top: -2px"/>
    
this.inerror防止后面设置的图片也找不到，陷入死循环中。参考：http://blog.csdn.net/cs41806516/article/details/52206513