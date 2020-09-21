### 控制盒子的生成类型
display [值及描述](https://www.w3.org/TR/CSS22/visuren.html#display-prop) 。

position [值及描述](https://www.w3.org/TR/CSS22/visuren.html#choose-position)

float [值及描述](https://www.w3.org/TR/CSS22/visuren.html#float-position)

### 文档流 & 文本流
文本流相对于盒子模型，文档流相对于段落。

* [HTML 的文档流和文本流分别是什么？](https://www.zhihu.com/question/21911352/answer/102028085)
* [w3文档](https://www.w3.org/TR/CSS22/visuren.html#positioning-scheme)

### 三种位置：
* Normal flow （正常流）
* Float （脱离文本流）
* Absolute （脱离文本流）

### display position float 三者之间的关系
* display 为 none 则 position 和 float 不会被应用，盒子将不会被产生。
* 否则，如果 position 的值是 absolute 或者 fixed，盒子就是**绝对定位**，float的计算值为空，display 被设定为表。盒子的位置将取决于 top right bottom 和 left 以及盒子的内容。
* 否则，如果 float 值不为 none，盒子将会**浮动**，display 被设定为表。
* 否则，如果原属是根元素，display 会被设置为表 except that it is undefined in CSS 2.2 whether a specified value of 'list-item' becomes a computed value of 'block' or 'list-item'.
* 否则，the remaining 'display' property values apply as specified. 估计是**文档流**

  [表](https://www.w3.org/TR/CSS22/visuren.html#dis-pos-flo)

可以利用 @support not (属性：值) 指定如果浏览器不支持该特性时候的做法。

BFC(Block formatting content)是浏览器渲染区块的一个单位，BFC之间不会发生margin collapsing。
[BFC](https://www.lisa33xiaoq.net/138.html)
