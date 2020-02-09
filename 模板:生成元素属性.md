## a : 设置属性

    {
        e:"div",
        a:{
            id:"sampleid",
            class:"sampleclass"
        }
    }

渲染结果
    
    <div id="sampleid" class="sampleclass"></div>

a的成员的属性名和值将用作渲染出来的节点的属性名和值。

当需要生成的属性名包含特殊字符时，可以使用引号将属性名包括在内。

     a:{
          "data-sample":"sample data"
     }

a的成员也可是函数，以根据数据生成不同的属性。

     a:{
         class:function(p){
              if(p.data.field==="a"){
                   return "classa";
              }else{
                   return "classb";
              }
         }
     }

传入参数的结构如下：

     { container:container,data:data}

函数需要返回字符串作为生成的属性值。
