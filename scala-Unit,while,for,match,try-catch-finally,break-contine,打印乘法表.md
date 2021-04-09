Unit
---
* 无返回值是`()`与java void不同,字符串!= Unit永远为true

while
---
* while无返回值一般要用 var 变量去接受变量改变的结果

for
---
* for循环有返回值，可多重嵌套,可加if过滤
```
for 子句 yield 代码体
val filesHere=(new java.io.File(".")).ListFiles
def fileLines(file:java.io.File)=scala.io.Source.fromFile(file).getLines().toList
val forLineLengths=
for {
file <- filesHere
if file.getName.endsWith(".scala")
line <- fileLines(file)
trimmed = line.trim
if trimmed.matchs(".*for.*")
} yield trimmed.length
```

try catch finally
---
```
import java.io.FileReader
import java.io.IOException
val file =new FileReader("input.txt")
try {

} catch {
case ex :IOException
} finally {
file.close()
}
```
match 
---
* match每次只会进一个，java switch是不符合依次往下执行可选项；且match有返回值
```
val firstArg = if (!args.isEmpty) args(0) else ""
val friend=firstArg match {
case "salt"=> "pepper"
case "chips" => "salsa"
case "eggs" => "bacon"
case _ => "huh?"
}
println(friend)
```
break continue
---
* java
```
int i=0;
boolean foundIt = false;
while (i<args.length) {
  if (args[i].startsWith("-"))
    i=i+1;
    continue;
  }
  if (args[i].endsWith(".scala")){
    foundIt=true;
    break;
  }
  i=i+1;
}
```
* scala
```
var i=0
var foundIt=false
while (i<args.length && !foundIt){
  if (!args(i).startsWith("-")){
    if (args(i).endsWith(".scala")) foundIt=true
  }
  i=i+1
}
```
***
```
def searchFrom(i:Int):Int={
if (i>=args.length) -1
  else if (args(i).startsWith("-")) searchFrom(i+1)
  else if (args(i).endsWith(".scala")) i
  else searchFrom(i+1)
}
val i=searchFrom(0)
```
***
```
import scala.util.control.Breaks._
import java.io._
val in=new BufferedReader(new InputStreamReader(System.in))
breakable {
  while (true){
    println("? ")
    if (in.readLine() == "") break
  }
}
```
打印乘法表
---
```
def printMultiTable()={
  var i=1
  while (i<=10) {
    var j=1
    while (j<=10){
      val prod =(i*j).toString
      var k=prod.length
      while (k < 4){
        print(" ")
        k+=1
      }
      print(prod)
      j+=1
    }
    println()
    i +=1
  }
}
```
***
```
def makeRowSeq(row:Int)={
  for (col <- 1 to 10) yield {
    val prod = (row*col).toString
    val padding = " " * (4-prod.length)
    padding+prod
  }
}

def makeRow(row:Int)= makeRowSeq(row).mkString
def multiTable()={
  val tableSeq=
    for (row <- 1 to 10 )
    yield makeRow(row)
  tableSeq.mkString("\n")
}
```