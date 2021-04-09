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