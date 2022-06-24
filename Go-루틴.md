# Go루틴
> Go 런타임이 관리하는 논리적 스레드
* 그렇군...
* 비동기적으로 함수 실행함. 그래서 여러코드 동시에 실행할 때 씀. 
### 그 외 이해 안 가지만 알아야하는 설명
* OS 스레드보다 훨씬 가볍게 비동기 Concurrent(동시) 처리 구현하려고 만든 것.
* 여러 goroutine이 가끔 하나의 OS 스레드로도 실행됨. 대단한 건가봄.
* Go 채널이란 걸로 goroutine 간 통신 쉽게 할 수 있게 함. 그렇군...
### 간단 예제
```go
func say(s string) {
    for i := 0; i < 10; i++ {
        fmt.Println(s, "***", i)
    }
}

func main() {
    say("Sync")

    go say("Async1")
    go say("Async2")
    go say("Async3")

    time.Sleep(time.Second * 3)
}
```
* main()의 첫 줄 say()는 동기적 호출이니 이 함수 실행이 완전히 끝나야 다음 라인으로 넘어감.
* 그런데 그 다음에 나오는 go가 붙은 say()들은 비동기 호출임. 얘네는 별도 Go루틴에서 동작하면서 메인 루틴은 다음 라인(time.Sleep) 실행함. 

## 익명함수 Go루틴
익명함수 비동기로 실행하고 싶으면 go 키워드 바로 뒤에 익명함수 정의하면 됨.

## 다중 CPU 처리
* 