List
===
```
package scala 
abstract class List[+T] {
  def isEmpty:Boolean
  def head:T
  def tail:List[T]
}//+协变 可以将类型为List[Int]的值赋值给List[Any]的变量

//抽象方法在子对象Nil和子类::中实现
case object Nil extends List[Nothing] {//协变Nil兼容List类型的每个实例
  override def isEmpty=true
  def head:Nothing=throw new NoSuchElementException("head of empty list")
  def tail:List[Nothing]=throw new NoSuchElementException("tail of empty list")
}
//::类 读作"cons",英文的"construct"
final case class ::[T](hd:T,tl:List[T]) extends List[T] {
  def head = hd
  def tail = tl
  override def isEmpty:Boolean= false
}
//简化
final case class ::[T](head:T,tail:List[T]) extends List[T] {
  override def isEmpty:Boolean= false
}

//List所有其他方法都可以用这三个基本方法编写
def length:Int = if (isEmpty) 0 else 1+tail.length
def drop(n:Int):List[T]=
  if (isEmpty) Nil
  else if (n<=0) this else tail.drop(n-1)
def map[U](f:T=>U):List[U]= if (isEmpty) Nil else f(head) :: tail.map(f)

//List类中 :: 方法定义
def ::[U >: T](x:U):List[U]=new scala.::(x,this)//U必须是元素类型T的超类
```

ListBuffer类
===
```
//列表典型访问模式是递归，如要对某列表所有元素加一而不用map
def incAll(xs:List[Int]):List[Int]= xs match {
  case List()=>List()
  case x::xs1 => x+1 :: incAll(xs1)
}
//incAll调用是在::操作里不是尾递归，每次递归都需要一个新的栈帧，浪费资源

var result=List[Int]()
for (x <- xs) result =result ::: List(x+1)
result
//低效，:::耗时和首个操作元长度成正比，整个操作耗时和列表长度的平方成正比

import scala.collection.mutable.ListBuffer
val buf=new ListBuffer[Int]
for (x <- xs) buf +=x+1
buf.toList
//这种高效

package scala.collection.immutable
final class ListBuffer[T] extends Buffer[T] {
  private var start:List[T]=Nil//缓存保存的所有元素的列表
  private var last(): ::[T] = _
  private var exported:Boolean = false//是否通过toList转List
  ...
}

override def toList:List[T] ={
  exported =!start.isEmpty
  start
}

override def += (x:T) ={
  if (exported) copy()
  if (start.isEmpty) {
    last0=new scala.::(x,Nil)
    start=last0
  } else {
    val last1=last0
    last0=new scala.::(x,Nil)
    last1.tl=last0
  }
}
```

List类的实践
===
```
//map
final override def map[U](f:T=>U):List[U]={
  val b=new ListBuffer[U]
  var these=this
  while (!these.isEmpty){
    b+=f(these.head)
    these=these.tail
  }
  b.toList
}
```