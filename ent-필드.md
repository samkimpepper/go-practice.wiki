## UUID
```
field.UUID("id", uuid.UUID{}).Default(uuid.New)
```
* id 필드를 딱히 선언하지 않아도 자동으로 생성된다고 함. 근데 int형에 자동 증가되는 거라
* 고유 id를 만들고 싶으면 위처럼 선언하면 됨. 

## Dialect
```
field.Float("amount").
    SchemaType(map[string]string{
        dialect.MySQL: "decimal(6,2)",
    }),
```
* MySQL MBR 같은거 선언할 때 이런 식으로 해야될 듯. 

## 날짜
```
field.Time("updated_at").Default(time.Now).UpdateDefault(time.Now),
```
* 수정될 때마다 날짜 수정하려면 뒤에 UpdateDefault()도 붙여주면 되는 구나. 편리해보임.

## Optional
* DB에서 널로 세팅되어도 될 때. 

## 비밀번호 인코딩 : Sensitive Fields
```
field.String("password").Sensitive()
```
* 출력되지 않고... 생략한다고 하는데 무슨 소린지 잘 모르겠다. 아무튼 해싱 함수 안 써도 된다는 거겠지?

## Enum
```
field.Enum("size").
    Values("big", "small"),
```
* 따로 Enum 타입 별도로 선언하지 않아도 되는게 좋아보임. 

```
field.Enum("shape").
    GoType(property.Shape("")),
```
* 커스텀 Go 타입 쓸 거면 이렇게. 근데 string으로 변환할 수 있어야 된다고 함.
* 아... 이렇게 하고 또 인터페이스를 선언해줘야한다고 하네. 이건 나중에 보자. 