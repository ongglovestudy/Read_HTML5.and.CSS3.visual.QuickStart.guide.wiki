# ⁄Welcome to the Read_HTML5.and.CSS3.visual.QuickStart.guide wiki!

## CSS规则

### 媒体查询
[w3c 文档](https://www.w3.org/TR/CSS22/media.html)

构造规则
选择器定义、选择 伪类 为元素
规则的使用 添加文本样式
冲突
计算优先级

## CSS布局

### 盒子模型
[w3c 文档](https://www.w3.org/TR/CSS22/box.html)
* margin
Collapsing margins 塌陷
* padding
* border

### 控制盒子的生成类型
display 控制着盒子的类型，[值及描述](https://www.w3.org/TR/CSS22/visuren.html#display-prop) 。

### 文档流 & 文本流
文本流相对于盒子模型，文档流相对于段落。

* [HTML 的文档流和文本流分别是什么？](https://www.zhihu.com/question/21911352/answer/102028085)
* [w3文档](https://www.w3.org/TR/CSS22/visuren.html#positioning-scheme)

### 三种位置：
* Normal flow
* Float
* Absolute

#### display position float 三者之间的关系
* display 为 none 则 position 和 float 不会被应用，盒子将不会被产生。
* 否则，如果 position 的值是 absolute 或则 fixed，盒子就是**绝对定位**，float的计算值为空，display 被设定为表。盒子的位置将取决于 top right bottom 和 left 以及盒子的内容。
* 否则，如果 float 值不为 none，盒子将会**浮动**，display 被设定为表。
* 否则，如果原属是根元素，display 会被设置为表 except that it is undefined in CSS 2.2 whether a specified value of 'list-item' becomes a computed value of 'block' or 'list-item'.
* 否则，the remaining 'display' property values apply as specified. 估计是**文档流**

[表](https://www.w3.org/TR/CSS22/visuren.html#dis-pos-flo)

float & absolute 都脱离了文档流


响应式布局
定位、层叠上下文、边距折叠、浮动布局、flex布局、grid布局


## 杂项
特殊字符、空格
文件命名规范
地标角色
script位置和加载顺序的关系
列表、表格CSS