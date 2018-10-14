## t : 内容模板

接受以下四种形式：

1. html串
2. [[template模板对象|render/template]]
3. 函数
4. 由1/2/3组成的数组

### html串模板
模板可以是任意html字符串，唯一的要求是html结构必须封闭。

    t:"<div>this is a html template.</div>"

可以在模板中使用[[数据漫游器|render/datarover]]渲染动态内容。

    t:"<div>this is a html template with datarover: data:[[datarover]]</div>"

### template模板对象
模板也可以嵌套使用，子模版的结构也符合[[template|render/template]]的约定。

    { 
        e:"table",
        t:{
            e:"tr",
            datapath:"pathofrowdata"
            t:{
                e:"td",
                t:"[[datarover]]"
            }
        }
    }

### 函数
有时候需要根据数据条件性的渲染不同的内容，此时可以使用函数模板。

    {
        e:"div",
        t:function(p){
            <function body>
        }
    }

渲染器会将当前DOM容器和数据通过参数传递给函数模板，参数结构如下：

    {
        container:container,
        data:data
    }

### 数组
模板也可以是由串模板、对象模板和函数模板组成的数组。

    { 
        e:"div",
        t:[
            "<h1>模板数组</h1>",
            "<p>这是一个串模板</p>",
            {
                e:"p",
                t:"这是一个对象模板"
            },
            function(d){
                //这是一个函数模板
                var e=document.createElement("div");
                e.innerText=d.data.field;
                d.container.appendChild(e);
            }
        ]
    }


通过以上四种形式的模板组合嵌套可以渲染出任意复杂结构的页面。