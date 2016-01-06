1.function a(b){
  if(typeof b==='object'){b.name='marry';}
  else{b=1;alert(b)}
}
var c={name:'john'}
var d=2;
a(c);
a(d);
console.log(c);
console.log(d);

输出结果：
Object { name="marry"}
2

2.var setObj = function(o){
    o.name = 'xiaoming';
    o = {};
    o.name = 'xiaohong';
}

var p = {
    name:'xxx',
    age:'24'
};

setObj(p);

console.log(p);

输出结果：
{name:'xiaoming',age:'24'}


js中函数方法对于参数的传递，不同的参数有不同的传递方式.对象的传递是引用传递，number类型和string类型的传递是值传递。
