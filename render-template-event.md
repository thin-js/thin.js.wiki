## event : 添加事件侦听器

    {
        e:"div",
        t:"event sample",
        event:{
            click:function(p){
                alert("click");
            },
            dblclick:function(p){
                alert("dblclick");
            }
        }
    }

event的成员名作为侦听的事件名，值函数作为event handler。

handler的传入参数结构如下：

    {
        sender:{事件源},
        event:{事件},
        type:{事件类型},
        org_data:{原始数据},
        new_data:{新数据}
    }