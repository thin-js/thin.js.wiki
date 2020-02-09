# element template

模板可以是一个javascript对象。
```javascript
        template:{
                e:"div",
                t:"hello world！"
        }
```
对象可以有以下成员：

|成员|类型|说明|
|--|--|--|
|e|string|元素名|
|t|string<br/>object<br/>array<br/>function|子模板|
|id|
|class|
|name|string|html name属性|
|style|object|样式表|
|width|
|height|
|title|string|生成标题标签，当e=fieldset时，生成legend，当e=field/f1/f2/f3时在元素内生成label标签，e为其他值是无效
|a|object|html属性|
|click|function|点击事件处理函数|
|event|object|事件处理函数定义|
|data|object|数据
|datapath|string|数据路径
|options|string</br>array</br>object|选项值|
|value||输入项设置值
|selected|string|给select下拉选择框设置选中值，建议用value替代。|
|bind||双向绑定数据

* [[模板 : element : 生成元素属性]]
* [[模板 : element : 使用数据]]
* [[模板 : element : 控制样式]]
* [[模板 : element : 处理事件]]
