## 基本语法
渲染器是一个jQuery扩展，语法如下：

    $(selector).render({
         data:data,
         template:template
    })

按照template依据data渲染到selector指定的元素中。

## template
渲染模板，Object，可以包含以下属性：

### e
指定渲染出的DOM element的元素名

### [[t|render/t]]
渲染到元素中的内容的模板。

### [[datapath|render/datapath]]
数据路径

### [[a|render/a]]
设置属性

### [[style|render/style]]
设置样式

### [[options|render/options]]
生成options

### [[selected|render/selected]]
指定selected值

### [[click|render/click]]
点击事件

### [[event|render/event]]
绑定事件侦听器
