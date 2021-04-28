```
case class Person(name:String,isMale:Boolean,children:Person*)
val lara=Person("Lara",false)
val bob=Person("Bob",true)
val julie=Person("Julie",false,lara,bob)

persons withFilter (p => !p.isMale) flatMap (p => (p.children map (c=> (p.name,c.name))))
//等同于
for (p <- persons; if !p.isMale; c<-p.children) yield (p.name,c.name)
//所有yield结果的for表达式都会被翻译成对高阶函数map,flatMap,withFilter的调用
//所有不带yield的for表达式被翻译成withFilter和foreach
```
* filter与withFilter区别，filter会返回中间collection，filter.map操作可以用withFilter代替

for表达式
---
```
//格式 for (seq) yield expr;seq是一个序列的生成器，定义和过滤器，以分号隔开
//生成器格式:pat <- expr ;定义格式:pat = expr ;过滤器格式:if expr
for (p<-persons;n=p.name;if (n startsWith "To")) yield n
```
for表达式查询
---
```
case class Book(title:String,authors:String*)
val books:List[Book]=List(Book("The Java Language Specification","Gosling, James"))
for (b<-books; a <- b.authors if a startsWith "Gosling") yield b.title
```
for推导式翻译
---
* 带yield的for可用map,flatMap,withFilter来翻译
```
for (x <- expr1) yield expr2
expr1.map(x => expr2)

for (x<-expr1 if expr2) yield expr3
expr1 withFilter(x=> expr2) map (x=>expr3)

for (x<-expr1;y<-expr2;seq) yield expr3
expr1.flatMap(x=> for (y<-expr2;seq) yield expr3)

//翻译生成器中的模式
for ((x1,...,xn) <- expr1 ) yield expr2
expr1.map {case (x1,...,xn) => expr2}
//或
for (pat <- expr1) yield expr2
expr1 withFilter {
  case pat=> true
  case _ => false
} map {
  case pat=>expr2
}

//翻译定义
for (x<- expr1; y=expr2;seq) yield expr3
for ((x,y) <- for (x<-expr1) yield (x,expr2);seq) yield expr3
```
***
```
for (x <- expr1) body
expr1 foreach (x=>body)

for (x<-expr1;if expr2;y<-expr3) body
expr1 withFilter (x=> expr2) foreach  (x=> expr3 foreach (y=> body))

var sum=0
for (xs <- xss;x <- xs) sum+=x
var sum=0
xss foreach (xs=>xs foreach( x=> sum+=x))
```
泛化
---
* 如果类型只定义了map 将允许包含单个生成器的for表达式
* 同时定义了map和flatMap,将允许包含多个生成器的for表达式
* 定义了foreach,将允许for循环（单个或多个生成器）
* 定义了withFilter 将允许for表达式中以if开头的过滤器表达式
```
//每个map，flatMap，filter的应用可以用for表达式表示
object Demo {
  def map[A,B](xs:List[A],f:A=>B):List[B]=for (x <- xs) yield f(x)
  def flatMap[A,B](xs:List[A],f:A=>List[B]):List[B]=for (x<-xs;y<-f(x)) yield y
  def filter[A](xs:List[A],p:A=>Boolean):List[A]=for(x<- xs if p(x)) yield x
}

abstract class C[A] {
  def map[B](f:A=>B):C[B]
  def flatMap[B](f:A=>C[B]):C[B]
  def withFilter(p:A=>Boolean):C[A]
  def foreach(b:A=>Unit):Unit
}
```
