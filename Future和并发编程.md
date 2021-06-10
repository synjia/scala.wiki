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
fallback.value//Some(Success(42))//fallbackTo从失败的future回退到另外一个future
```