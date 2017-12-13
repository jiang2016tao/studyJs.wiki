## bootstrap下拉菜单  
参考：https://v3.bootcss.com/components/#dropdowns  
自己写的在页面上经常会出现点击菜单打不开的现象，代码如下：  
```html
  <li id="global_column_li" class="dropdown inline-block-li m-r-10" data-container="body">
                    <a href="javascript:void(0)" id="test" class="dropdown-toggle" data-toggle="dropdown" data-container="body" aria-expanded="false" aria-haspopup="true">
                        <i id="global_column_id" class="glyphicon wbk-glyphicon wbk-glyphicon-Layout3_Dft select-drown" data-toggle="tooltip" data-original-title="视图排列" data-container="body" ims-metric-mouseover="clumnMouse|over" ims-metric-mouseleave="clumnMouse|leave"></i>
                    </a>
                    <ul class="dropdown-menu dropdown-menu-right" aria-labelledby="global_column_li">
                        <li>
                            <span class="dropdown-menu-title">视图排列</span>
                        </li>
                        <li class="">
                            <a class="text-left" ims-metric-act="columnClick" value="3">
                                <i class="wbk-menu-graph-type-size wbk-glyphicon-Layout3_Dft"></i>3列
                            </a>
                            <a class="text-left" ims-metric-act="columnClick" value="2">
                                <i class="wbk-menu-graph-type-size wbk-glyphicon-Layout2_Dft"></i>2列
                            </a>
                            <a class="text-left" ims-metric-act="columnClick" value="1">
                                <i class="wbk-menu-graph-type-size wbk-glyphicon-Layout1_Dft"></i>1列
                            </a>
                        </li>
                    </ul>
                </li>

```  