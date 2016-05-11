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
####题目拆解
该题目的要求是：封装一个函数bindThis，该函数有两个参数，第一个参数是一个内部有使用this指针的函数f，第二个参数是一个对象obj，执行bindThis之后，返回一个函数，该函数里面的this就被绑定到obj上面。。。好吧，我承认我刚看到这个时，也很晕，但是如果我把它写成下面的样子，是不是就感觉好多了呢？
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
####什么是this
this是Javascript语言的一个关键字。它代表函数运行时，自动生成的一个内部对象，只能在函数内部使用。具体的大家可以看看[阮一峰](http://www.ruanyifeng.com/blog)的[Javascript的this用法](http://www.ruanyifeng.com/blog/2010/04/using_this_keyword_in_javascript.html)
和变量不同，关键字this没有作用域的限制，嵌套的函数不会从调用它的函数中继承this。
简单的将this的指向分为四种情况：

- 函数调用

这是函数的最通常用法，属于全局性调用，其this的值不是全局对象Global（非严格模式下）就是undefined（严格模式下）。

- 对象方法调用

函数还可以作为某个对象的方法调用，这时this就指这个上级对象.

- 构造函数调用

所谓构造函数，就是通过这个函数生成一个新对象（object）。这时，this就指这个新对象。

- bind apply call

apply()是函数对象的一个方法，它的作用是改变函数的调用对象，它的第一个参数就表示改变后的调用这个函数的对象。因此，this指的就是这第一个参数。bind,call类似。

总结：**this指针就是，谁调用我，我就指向谁。**
###解决方法
首先，看到`this的绑定`这几个字，你是不想条件反射的想起了javascript的三剑客？