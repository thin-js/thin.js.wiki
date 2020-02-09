# 模板

thin.js目前可以使用以下六种模板：

1. 字符串模板
1. element模板
1. if模板
1. switch case模板
1. 函数模板
1. 前述五种模板组成的数组



## 字符串模板


## element

``` javascript
{e:"div",t:"hello world"}
```

渲染模板，Object，可以包含以下属性：

### e
指定渲染出的DOM element的元素名

### [[t|render/template/t]]
渲染到元素中的内容的模板。

### [[datapath|render/template/datapath]]
数据路径

### [[a|render/template/a]]
设置属性

### [[style|render/template/style]]
设置样式

### [[options|render/template/options]]
生成options

### [[selected|render/template/selected]]
指定selected值

### [[click|render/template/click]]
点击事件

### [[event|render/template/event]]
绑定事件侦听器

## if
``` javascript
{
   if: (poledance.user !== undefined && poledance.user.maker !== undefined),
   then: {
      e: "tab-nav",
      t: "warehouse",
      click: poledance.warehouse
   },
   else: "hahaha!"
}
```
## switch case
``` javascript
{
   switch:"[[参数]]",
   case:{
       "条件1":"template1",
       "条件2":"template2"
       default:"default template"
   }
}
```
## 函数模板

## 模板数组


