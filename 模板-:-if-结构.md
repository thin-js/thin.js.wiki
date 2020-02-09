# sample
``` JavaScript
{
   if:(a===1),
   then:{e:"div",t:"true template"},
   else:{e:"div",t:"false template"}
}
```
#### 布尔条件
if条件可以是布尔值或者布尔表达式。

#### 函数条件
条件也可以由函数来提供，当条件是一个函数时，thin.js会将当前容器和绑定的数据作为成员传递给函数，而函数应返回一个布尔值。

``` JavaScript
{
   if:(p)=>{
      return p.data.role==='销售'
   },
   then:{e:"div",t:"true template"},
   else:{e:"div",t:"false template"}
}
```