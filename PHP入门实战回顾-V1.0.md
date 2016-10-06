# PHP基础巩固教程
## 变量
### 变量类型
PHP 支持八种原始类型（type）。

四种标量类型：

string（字符串）
integer（整型）
float（浮点型，也作 double ）
boolean（布尔型）

两种复合类型：

array（数组）
object（对象）

两种特殊类型：

resource（资源）
NULL（空）
### 变量检测
isset — 检测变量是否设置

isset可以检测变量是否存在；对于NULL,isset也返回false。
### 变量类型判断
gettype — 获取变量的类型

is_
### 打印调试变量
echo 字符串

print_r 数组

var_dump 所有类型，打印变量的类型及值
### 变量类型转换
php中，变量的类型是可以随时转变的，非常灵活。最常见的是字符串与数字的转换；或是数字/字符串 ——>布尔值得转换。

字符串到数字的转换。从左到右截取，直到碰到合法的数字，截取出来的部分转成数字。

布尔值的判断，以下值，都被当成布尔值的假，而其他值，都被当成布尔值的真。"";"0"；0，0.0，false，NULL,array();
### 传值赋值与引用赋值
### 销毁变量
### 动态变量


# 参考
[网易云课堂](http://study.163.com/course/introduction/550009.htm#/courseDetail)

[布尔教育](http://www.itbool.com)

[学习论坛](http://www.zixue.it)

[菜鸟教程](http://www.runoob.com/php/php-tutorial.html)

[php100中文网](http://www.php100.com/)