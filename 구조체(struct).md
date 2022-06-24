# 📟 Struct
> 객체지향에서의 클래스 역할이긴 한데 좀 다름.
* 뭐가 다르냐면, 원래 객체지향에서 클래스는 필드와 메서드를 포함함.
* Go의 struct는 필드만 가짐. 
* 메소드는 별도로 분리해서 정의함. 어떻게 이럴 수가... 
C언어의 struct도 필드만 포함하지 않나. 아닌가. 함수 포인터도 있던가. 모르겠다.

## Struct 선언 : type
**정의**
```go
type user struct {
    name string
    password string
}
```
**객체 생성**
`u := user{}`

## Struct 객체 생성하는 법 여러가지
* 초기값 할당: `u := user{name: "Peppersamkim", password: "hellopepper"}`
* 내장함수 new(): `u := new(user)`
 * new() 쓰면 모든 필드를 Zero value로 초기화함. 

## 생성자
```go
type dict struct {
    data map[int]string
}

func newDict() *dict {
    d := dict{}
    d.data = map[int]string{}
    return &d
}
```
참 신기한 방법이네... 포인터 되게 자주 써서 벌써 무서움. 