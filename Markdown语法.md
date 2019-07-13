20190713  
#### 一、基础格式  
**加粗**  
*倾斜*  
***倾斜加粗***  
==标记文本==  
~~删除线~~  
>这是引用的内容  
#### 二、排序及区域划分    
三个以上的*或者三个以上的-  
***  
---  
*-+均可以作为无序列表，但需要加空格  
* 列表1  
- 列表2  
+ 列表3  
#### 三、超链接
超链接使用方法  
>[基本语法](https://www.jianshu.com/p/191d1e21f7ed)  
图片及带大小图片显示    
>图片: ![Alt](https://avatar.csdn.net/7/7/B/1_ralf_hx163com.jpg)  
>带尺寸的图片: ![Alt](https://avatar.csdn.net/7/7/B/1_ralf_hx163com.jpg =30x30)  
#### 四、字体、字号、颜色  
<font face="黑体">我是黑体字</font>  
<font face="微软雅黑">我是微软雅黑</font>  
<font face="STCAIYUN">我是华文彩云</font>  
<font color=#0099ff size=7 face="黑体">color=#0099ff size=72 face="黑体"</font>  
<font color=#00ffff size=72>color=#00ffff</font>  
<font color="red" size=72>color=red</font>  
Size：规定文本的尺寸大小。可能的值：从 1 到 7 的数字。浏览器默认值是 3  
[具体说明见url](https://blog.csdn.net/woswod/article/details/82753451)  
[RGB颜色对照表](http://tool.oschina.net/commons?type=3)  
#### 五、背景色  
Markdown本身不支持背景色设置，需要采用内置html的方式实现：借助 table, tr, td 等表格标签的 bgcolor 属性来实现背景色的功能。举例如下：  
<table><tr><td bgcolor=orange>背景色是：orange</td></tr></table>  
< table >< tr >< td bgcolor=orange >背景为橙色< /td >< /tr >< /table >

#### 六、表格
表头|表头|表头
:---|:--:|---:
内容左对齐|内容居中对齐|内容右对齐  

#### 七、代码引用  
单行代码    
`create database hero`  

代码块  
```
    function fun(){
         echo "这是一句非常牛逼的代码";
    }
    fun();
```
