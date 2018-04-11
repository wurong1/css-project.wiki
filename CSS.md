# css总结相关
1. margin: 0 auto;只适用于div的水  
2. border和padding 默认会让div内容撑开，会让div的高度增加，使用box-sizing: border-box元素的内边距和边框就不会增加它对的宽度  
3. 根据不同浏览器设置 -webkit-,-moz-   
4. relative是相对于它正常位置 float{:target="_blank"}  
5. 两列布局，absolute + margin-left,float + margin-left, flex  
6. display  
块元素默认display:block;行内非替换元素(a,span)默认为display：inline;行内替换元素(input)默认为display:inline-block;  
a.display:none;不显示该元素，也不会保留该元素原先占有的文档流位置。  
b.display:block;转换为块级元素。  
c.display:inline;转换为行内元素。  
d.display:inline-block;转换为行内块级元素。  
7. float  
当把行内元素设置完float:left/right后，该行内元素的display属性会被赋予block值，且拥有浮动特性。行内元素去除了之间的莫名空白。  
8. position  
当为行内元素进行定位时，position:absolute与position:fixed.都会使得原先的行内元素变为块级元素。  
[行内元素与块级元素](https://www.jianshu.com/p/d69878549d92)  