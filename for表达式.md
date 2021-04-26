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