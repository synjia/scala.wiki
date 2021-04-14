List
===
* List 字面量：列表和数组很像，不过列表是不可变的，列表元素不能赋值改变，其次，链表结构是递归的（链表），而数组是平的。
* List类型，与数组一样，列表也是同构的：同一个列表的所有元素必须是相同类型；scala 列表类型是协变的，若S是T的子类型，则List[S]是List[T]的子类型，List[Nothing]是底类型。
* 构建列表：所有列表都构建自：Nil和::(读作 cons)；Nil表示空列表，中缀操作符::表示在列表前追加元素。::是右结合的，A::(B::C)等同于A::B::C
列表基础操作
---
* head 返回列表的第一个元素
* tail 返回列表中除第一个元素的其他所有元素
* isEmpty 返回列表是否为空列表
```
//空列表插入排序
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
