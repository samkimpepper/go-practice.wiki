## MariaDB
MySQL만 서술되어 있어서 MariaDB는 안되나 싶었는데, 레포지토리 가보니까 MariaDB 태그도 있는걸 봐서 MySQL 쓰면 되는 것 같다. 

## 설치
```go
go get -u github.com/go-sql-driver/mysql
```

## import
```go
_ "github.com/go-sql-driver/mysql"
```
alias로 _ 쓰면 init 함수만 호출하는 거라고 했었는데... MySQL 드라이버 뭐시기를 호출하나봄.

## DB 연결
```go
client, err := ent.Open("mysql", "<<user>>:<<password>>@tcp(<<endpoint>>:<<port>>)/
<<DB 이름>>?parseTime=True")
	if err != nil {
		log.Fatalf("failed connection database: %v", err)
	}

	defer client.Close()
```
* <<>>에다가 각자 DB 사정에 맞게 기입하면 됨. RDS로 함. MariaDB도 그냥 MySQL이라고 하네.
* defer로 DB 닫기 예약하고.

## 스키마 만들기
```go
if err := client.Schema.Create(context.Background()); err != nil {
	log.Fatalf("failed creating schema: %v", err)
}
```
* JPA 할 땐 테이블 알아서 삭제하고 다시 만들어주고 그랬는데... 여기선 DB 이름을 DB 연결할 때 지정을 해줘도 내가 직접 지정한 이름대로 만들어줘야됨. 성가시다.
* 내일 DB 알아서 만들어주는 방법 없나 찾아봐야겠다. 방금 찾아봤는데 없단다.

몇 가지 알아야 할 규칙
* 테이블 새로 만들어줌 
* 컬럼도 새로 만들어줌
* 컬럼 타입 바뀌면 그것도 반영해줌(int -> bigint 같은)
* 삭제 -> `client.Schema.Create(context.Background(), migrate.WithDropColumn(true),);`
그런데... 내가 엔티티 수정할 때마다 `go generate ./ent` 해야되는 거 아니었나? 그냥 파일 수정하고 Ctrl+S 누르고 저 옵션 주고 실행하면 알아서 해주는 거였나? 
방금 해봤는데 안 되는데....;; 
