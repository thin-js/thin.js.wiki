## click : 绑定click事件处理函数

    {
        e:"a",
        t:"click sample",
        click:function(p){
            alert("hi!");
        }
    }


传入参数结构

    {
        sender:{事件引发元素},
        org_data:{原始数据},
        new_data:{新数据}
    }

