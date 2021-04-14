List
===
* List 字面量：列表和数组很像，不过列表是不可变的，列表元素不能赋值改变，其次，列表结构是递归的（链表），而数组是平的。
* List类型，与数组一样，列表也是同构的：同一个列表的所有元素必须是相同类型；scala 列表类型是协变的，若S是T的子类型，则List[S]是List[T]的子类型，List[Nothing]是底类型。
* 构建列表：所有列表都构建自：Nil和::(读作 cons)；Nil表示空列表，中缀操作符::表示在列表前追加元素。::是右结合的，A::(B::C)等同于A::B::C
列表基础操作
---
* head 返回列表的第一个元素
* tail 返回列表中除第一个元素的其他所有元素
* isEmpty 返回列表是否为空列表
```
//插入排序
def isort(xs:List[Int]):List[Int] =
  if (xs.isEmpty) Nil
  else insert(xs.head,isort(xs.tail))
def insert(x:Int,xs:List[Int]):List[Int]=
  if (xs.isEmpty || x<=xs.head) x::xs
  else xs.head :: insert(x,xs.tail)
```
***
```
//列表模式匹配
def isort(xs:List[Int]):List[Int] =xs match {
  case List() => List()
  case x::xs1 => insert(x,isort(xs1))
}
def insert(x:Int,xs:List[Int]): List[Int] =xs match {
  case List() => List(x)
  case y::ys => if (x<=y) x:: xs else y :: insert(x,ys)
}
```
List类初阶方法
---
* 合并两个列表 xs:::ys 这也是右结合的，xs:::ys:::zs 会被解读成 xs:::(ys:::zs)
```
def append[T] (xs:List[T],ys:List[T]):List[T]=
  xs match {
    case list() => ys
    case x::xs1 => x:: append(xs1,ys)
  }
```
* 获取列表长度：length.消耗与元素数量成正比的时间所以 xs.length == 0不如 xs.isEmpty
* init和last 是tail和head的对偶（dual）方法.init是返回除最后一个元素外的所有元素。遍历整个列表比tail和head耗时。
* 反转列表reverse，最好将数据组织成大多数方法都发生在列表头部而不是尾部
* drop,take,splitAt. 
```
xs take n//返回列表xs前n个
xs drop n//返回列表除前n个外的其他元素
xs splitAt n //等同于 (xs take n,x drop n)
```
* 元素选择：apply和indices
```
//apply方法支持从任意位置选取元素
val abcde = List(a,b,c,d,e)
abcde apply 2 //返回c
//可以简化为
abcde(2)
//xs(n)的耗时与下标n成正比 xs apply n 等于 (xs drop n).head
abcde.indices//返回索引排序
```
* 扁平化列表的列表：flatten,接受一个列表的列表并将它扁平化
```
List(List(1,2),List(3),List(),List(4,5)).flatten
//得List(1,2,3,4,5)
```
* zip和unzip
```
//若两列表长度不同，则没有配对上的元素会被丢弃
val zipped=abcde zip List(1,2,3)//得List((a,1),(b,2),(c,3)) unzip返回两列表
abcde.zipWithIndex //得List((a,0),(b,1),(c,2),(d,3),(e,4))
```
* 显示列表：toString,mkString
```
//mkString(pre,sep,post) pre前缀，sep列表元素分隔符，post后缀
//addString(buf，pre,sep,post) 将构建的字符串追加到buf这个StringBuilder对象
```
* 转换列表 iterator,toArray,copyToArray
```
//List类toArray 与 Array类toList
xs copyToArray(arr,start)//将列表xs所有元素复制到数组arr 从下表start开始
val arr1=new Array[Int](10)
List(1,2,3) copyToArray (arr2,3)//得Array(0,0,0,1,2,3,0,0,0,0)
val it =abcde.iterator //列表放入迭代器
```
* 比插入排序更高效的归并排序
```
def msort[T](less: (T,T)=> Boolean)
  (xs:List[T]):List[T]={
  def merge(xs:List[T],ys:List[T]):List[T]=
    (xs,ys) match {
      case (Nil,_)=> ys
      case (_,Nil)=> xs
      case (x :: xs1,y :: ys1) => if (less(x,y)) x :: merge(xs1,ys) else y :: merge(xs,ys1)
   }
  val n = xs.length/2
  if (n ==0 ) xs else {
    val (ys,zs) = xs splitAt n
    merge(msort(less)(ys),msort(less)(zs))
  }
  }
//使用
msort((x:Int,y:Int)=> x<y)(List(5,7,1,3))//得List(1,3,5,7)
val intSort = msort((x:Int,y:Int)=> x<y) _ //柯里化，定制某种函数
intSort(List(5,7,1,3))//使用
```
List类的高阶方法
---
* 列表作映射 map,flatMap,foreach

