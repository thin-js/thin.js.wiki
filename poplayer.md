## poplayer : 弹出浮层

### 使用render渲染浮层

    poplayer({
        header:headertext,
        data:data,
        template:template
    });

[[template|render/template]]语法与[[render]]完全一样。

### 自定义渲染浮层

    poplayer({
        header:headertext,
        render:function(p){
            //my code here...
        }
    });

渲染函数传入参数结构

    {
        container:{popbodycontainer}
    }

