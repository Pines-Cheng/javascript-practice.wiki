###题目
封装函数 f，使 f 的 this 指向指定的对象 。
####输入例子
```
bindThis(function(a, b) {
	return this.test + a + b；
}, {test: 1})(2, 3)；
```
####输出例子
```
6
```

###分析
该题目的要求是：封装一个函数bindThis，该函数有两个参数，第一个参数是一个内部有使用this指针的函数f，第二个参数是一个对象obj，执行bindThis之后，f函数里面的this.test就被绑定到obj上面。。。好吧，我承认我刚看到这个时，也很晕，但是如果我把它写成下面的样子，是不是就感觉好多了呢？
```
function f(a, b) {
	return this.test + a + b；
}

function bindThis(f, obj) {
	//你实现的部分
}

//执行函数
var a = bindThis(f,{test:1});
a(2,3);
```