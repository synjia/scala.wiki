* scala中Future与java中Future不同,必须引入隐式的执行上下文`import scala.concurrent.ExecutionContext.Implicts.global`
* Future有两个可轮询方法：`isCompleted`,`value`。对未完成的future调用，isCompleted返回false，value返回None。对完成的future调用
isCompleted返回true，value返回Some,里面包含一个`scala.util.Try[+T]`可能为`scala.util.Success[T]`或`scala.util.Failure[T]`。

使用Future
---
```
import scala.concurrent.ExecutionContext.Implicts.global
val fut=Future {Thread.sleep(10000);21+21}
val result=fut.map(x=>x+1)
result.value//Option[scala.util.Try[Int]]=Some(Success(43)) 创建fut,计算21+21，42+1可能被三个不同线程执行

for {
x<-Future{Thread.sleep(10000);21+21}
y<-Future{Thread.sleep(10000);23+23}
} yield x+y//Some(Success(88))

//创建Future,Future.failed、Future.successful、Future.fromTry、Promise
Future.successful {21+21}//创建一个已经成功完成的future
Future.failed(new Exception("bummer!"))//创建一个已经成功失败的future
import scala.util.{Success,Failure}
//Future.fromTry()从给定的Try创建一个已经完成的future
Future.fromTry(Success {21+21})
Future.fromTry(Failure(new Exception("bummer!")))
//可用success,failure,complete方法完成promise
val pro=Promise[Int]
val fut=pro.future
fut.value//None
pro.success(42) 
fut.value//Some(Success(42))

//filter校验,withFilter与for循环带if相同结果
val fut=Future {42}
val valid=fut.filter(res=>res>0)//若符合则正常返回，不符合则NoSuchElementException
//collect同时校验加转换
val valid=fut collect {case res if res>0 =>res + 46}

//处理失败：failed,fallbackTo,recover,recoverWith
val failure=Future {42/0}
failure.value//Option[scala.util.Try[Int]]=Some(Failure(java.lang.ArithmeticException:/ by zero))
val exceptedFailure=failure.failed
exceptedFailure.value//Option[scala.util.Try[Throwable]]=Some(Success(java.lang.ArithmeticException:/ by zero))
val success=Future {42/1}
val fallback=failure.fallbackTo(success)
fallback.value//Some(Success(42))//fallbackTo从失败的future回退到另外一个成功的future，若fallbackTo后future失败则返回failure的失败
val failedFallback=failure.fallbackTo(Future {val res=42;require(res<0);res})
failedFallback.value//Some(Failure(java.lang.ArithmeticException: / by zero))
val recovered=failedFallback recover {case ex:ArithmeticException=>-1}
recovered.value//Some(Success(-1)) recover失败的修复失败返回失败，成功的修复失败返回成功
val alsoRecovered=failedFallback recoverWith {case ex:ArithmeticException=> Future{42+46}}//recoverWith恢复成一个future

//同时映射两种可能 transform
val first=success.transform(
res=>res*-1,
ex=>new Exception("see cause",ex)
)

//组合Future:zip,Future.fold,Future.reduce,Future.sequence,Future.traverse
val zippedSuccess=success zip recovered
zippedSuccess.value//Some(Success(42,-1))
val futureNums=List(Future{21+21},Future{23,23})
val folded=Future.fold(futureNums)(0) {(acc,num)=>acc+num}//Some(Success(88))
val reduced=Future.reduce(futureNums) {(acc,num)=>acc+num}//Some(Success(88))
val futureList=Future.sequence(futureNums)//Some(Success(List(42,46)))
val traversed=Future.traverse(List(1,2,3)) {i=>Future(i)}

//执行副作用：foreach,onComplete,andThen
success.foreach(res=>println(res))
success onComplete {
case Success(res)=>println(res)
case Failure(ex)=>println(ex)
}//onComplete不保证顺序
val newFuture=success andThen {//andThen保证顺序
case Success(res)=>println(res)
case Failure(ex)=>println(ex)
}

//flatten,zipWith,transformWith
val flattened=Future{Future {42}}.flatten//将Future[Future[Int]]压成Future[Int]
val fut=Future {21+21}.zipWith(Future {"ans"+"wer"}) {
case (num,str)=>s"$num is the $str"
}//zipWith等于zip map
val flipped=success.transformWith {
case Success(res)=>Future {throw new Exception(res.toString)}
case Failure(ex)=>Future{21+21}
}//transform返回Try,transformWith返回future
```
Future测试
---
```
import org.scalatest.AsyncFunSpec
import scala.concurrent.Future
class AddSpec extends AsyncFunSpec {
  def addSoon(addends:Int*):Future[Int]=Future {addends.sum}
  describe("addSoon") {
    it("will eventually compute a sum of passed Ints"){
      val futureSum:Future[Int]=addSoon(1,2)
      futureSum map {sum=> asser(sum==3)}
    }
  }
}
```