序列
===
List
---
* 不可变链表
数组
---
* 与java数组基本一致
列表缓冲 ListBuffer
---
* 一些List耗时的操作可以用ListBuffer操作`toList`
数组缓冲 ArrayBuffer
---
* 与数组类似，可额外从序列头尾添加或移除元素
字符串 StrinOps
---
* Predef有从String到StringOps的隐式转换，可将任何字符串当序列处理
集和映射
===
* 默认Set,Map是不可变类型的
集Set
---
```
val words = mutable.Set.empty[String]//创建空集
//常见集的操作
val nums=Set(1,2,3)
nums + 5 //添加一个元素 返回Set(1,2,3,5)
nums - 3 //移除一个元素 返回Set(1,2)
nums ++ List(5,6) //添加多个元素返回Set(1,2,3,5,6)
nums -- List(1,2) //移除多个元素返回Set(3）
nums & Set(1,3,5,7) //获取两个集的交集 返回Set(1,3)
nums.size //返回集的大小
nums.contains(3) //检查是否包含
import scala.collection.mutable //引入可变集合
words += "the" //添加一个元素
words -+ "the" //移除一个元素
words ++= List("do","re","mi")//添加多个元素
words --= List("do","re")//移除多个元素
words.clear //移除所有元素
```
映射map
---
```
val nums=Map("i"->1,"ii"->2)
nums + ("vi"->6) //添加一个条目
nums - "ii" //移除一个条目
nums ++ List("iii"->3,"v"->5) //添加多个条目
nums -- List("i","ii") //移除多个条目
nums.size //返回映射大小
nums.contains("ii") 
nums("ii") //获取指定键的值
nums.keys  //返回所有键 返回字符串"i","ii"的Iterable
nums.keySet //以集合形式返回所有键
nums.values //返回所有值 返回1,2的Iterable
nums.isEmpty
import scala.collection.mutable
val words=mutable.Map.empty[String,Int]
words += ("one"->1)
words -= "one"
words ++=List("one"->1,"two"->2,"three"->3)//添加多个
words --=List("one","two")//移除多个
```
*默认的集和映射
```
//可变默认
scala.collection.mutable.HashSet()
scala.collection.mutable.HashMap()
//不可变默认
元素个数      set实现                       Map实现
0    scala.collection.immutable.EmptySet  scala.collection.immutable.EmptyMap    
1    scala.collection.immutable.Set1      scala.collection.immutable.Map1
2    scala.collection.immutable.Set2      scala.collection.immutable.Map2
3    scala.collection.immutable.Set3      scala.collection.immutable.Map3
4    scala.collection.immutable.Set4      scala.collection.immutable.Map4
5或更多scala.collection.immutable.HashSet  scala.collection.immutable.HashMap
```
* 集和映射排序
```
import scala.collection.immutable.{TreeSet,TreeMap}
val sc =TreeSet('f','u','n')//TreeSet(f,n,u)
val tm=TreeMap(3->'x',1->'x',4->'x')//Map(1->x,3->x,4->x)
```
* 可变和不可变集合的选择;不可变集合条目更少时节省空间
```
//不可变集不支持+=操作符
val people=Set("Nancy","Jane")//不可变集
people += "Bob"//报错

var people=Set("Nancy","Jane")//不可变集
people += "Bob"//不可变集变变量名称 等同于 可变集不变变量名称
var roughlyPi = 3.0
roughtlyPi += 0.1
```
初始化集合
---
```
//工厂方法
Array(1,2,3)
//特定的集合
val stuff=mutable.Set[Any](42)
//List构造集合
val colors=List("blue","yellow","red","green")
import scala.collection.immutable.TreeSet
val treeSet=TreeSet[String]() ++ colors
//转数组或列表
treeSet.toList  
treeSet.toArray
//可变和不可变集与映射间转换
import scala.collection.mutable
val mutaSet=mutable.Set.empty ++= treeSet //将不可变集treeSet转换为可变集
val immutaSet = Set.empty ++ mutaSet //将可变集 转换为不可变集
val immu = Map.empty ++ mutable.Map("i"-> 1,"ii"->2)
```
元组
---
```
//元组最长22，可存放不同类型的值
val longest=("aa",1)
longest._1//取值从1开始
longest._2
val (word,idx)=longest//元组赋值
```

