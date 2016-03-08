###JavaScript语法学习
---
#### 调试
---
* *alert(89899);* **弹窗**
* *console.log(55545);* **打印**

#### 定义变量
---
* var 变量名 = 变量值;
* 变量名 = 变量值;
* 在JavaScript中所有的变量都是这么定义的，编译器会识别变量的类型，不需要去指定类型，如果指定类型会报错，而且**在JS中语法是允许没有分号：;，在定义变量是还允许没有：var**这是JavaScript语法灵活的体现。

#### 数据类型
---
* number : 所有的数字类型，小数、整数、正数、负数
* string : 字符创类型，用双引号或者单引号隔开，“jack”、‘jack’
* object : 对象类型，例如：{ }、[ ]，数组也是属于对象类型
* function : 函数类型
* boolean : true 或者 false

##### 1、定义对象
---
* 在JavaScript中对象类型用 { } 括起来的
* 定义方式 ：
> *var 对象名称 = {
	属性名 ： 属性值,
	属性名 ： 属性值；
	};*
* 最简单的对象 var person = { };
* 属性与属性之间的链接不是分号是逗号 ，
* 属性名可以是字符串
* 在去对象的值时可以通过 `person['name']`取值

##### 2、定义函数
---
* 定义方式 ： 
> *function 函数名 （形参） {
		// 函数体
	}*
* 定义函数时形参可以为空值，在JavaScript中函数名一样，形参不同的函数**是同一个函数**；另外在函数体中都有一个属性**arguments，arguments 是一个数组，这个数组中包含了所有的形参**；

##### 3、构造函数
---
* 在JavaScript中没有类的概念，当然也没有所谓的继承，但是在JavaScript中如何去定义一种类型的对象呢？
* 在JavaScript中用了**构造函数**的概念来解决这一个问题
<pre><code>
	function Person () {
    	this.age = 30;
    	this.name = 'jack';
    	this.eat = function () {
        console.log(this.name + ' is ' + this.age + ' year old eat');
    	};
	}
	var person1 = new Person();
	var person2 = new Person();
	person1.age = 25;
	person1.name = 'tom';
	person2.age = 30;
	person2.name = 'jary';

	person1.eat();
	person2.eat();
</code></pre>

##### 4、遍历数组的方式
---
* 第一种方式
<pre><code>
	var array = [20, 10, 30, 'jack', 'tom', 'jary'];
	for (var i = 0, count = array.length; i < count; i++) {
     	console.log(array[i]);
	}
</code></pre>
* 第二种方式
<pre><code>
	// 这里temp不是array中的元素，而是array的元素下标，用for in 进行遍历时会将元素的的下标作为属性，与元素的值对应
	for (temp in array) {
    	console.log(array[temp]);
    }
</code></pre>
* `一般推荐使用第一种方式去遍历数组中的元素，因为在JavaScript中array[temp]，表示的是一个对象的属性名，这样很容易出现下面的错误` : 
<pre><code>
	// 会将array.name 的属性值也打印出来，而且下标不确定
	array.name = 88;
    array.sex = '男';
	for (temp in array) {
		console.log(array[temp]);
	}
</code></pre>

##### 5、常用运算符
---
* 双或运算符|| ： JS中 || 取值是，获取其中第一个为真的值
* 双与运算符&& ： JS中 && 执行会一直到第一个假值
* 案例 ： 
<pre><code>
	// 去12345中不为空的值
	var temp1 = '';
	var temp2 = '';
	var temp3 = '';
	var temp4 = 'tom';
	var temp5 = 'jack';
	var temp = temp1 || temp2 || temp3 || temp4 || temp5;
	console.log(temp);
	
	var  count = 11;
    count > 10 && console.log('count 大于 10');
</code></pre>
##### 4、常见的报错和注意事项
---
* NAN ： Not a number
* undefined : 变量没有被定义

#### JavaScript的特殊属性
---
