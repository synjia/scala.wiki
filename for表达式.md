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