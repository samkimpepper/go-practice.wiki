# 외래키 정의 방법
## 1) 1:1 다른 타입
* User는 Card 하나만 가질 수 있다.
  * `edge.To("card", Card.Type).Unique()`
  * _Unique()_ 붙이면 됨. 
* Card는 한 명의 User만 소유할 수 있다.
  * `edge.From("owner", User.Type).Ref("card").Unique().Required()`
  * Card는 User 없이는 존재할 수 없어서 _Required()_ 도 붙여야 함.
  * _From_인 쪽에서 _Ref()_도 붙여줘야 함. Card가 User에게 종속된 관계라 그런 듯(잘 모르겠음;)

## 2) 1:1 같은 타입
공식 문서에서는 linked-list에 비유하는데, 예를 들어 A 노드의 next가 B를 가리킨다면 B 노드의 prev는 A 노드를 가리킴.
* ⭕: `edge.To("next", Node.Type).Unique().From("prev").Unique()`
* ❌: `edge.To("next", Node.Type).Unique()`      
          `edge.From("prev", Node.Type).Ref("next").Unique()`

## 3) 뭔소리지 나중에 봐야지

## 4) 1:M 다른 타입
* User는 Pet 여러 마리를 소유할 수 있다.
  * `edge.To("pets", Pet.Type)` -> 여러 마리를 소유할 수 있으니 _Unique()_ 가 없는 것이 1)과의 차이점.
* Pet은 한 명의 User에게만 소유될 수 있다.
  * `edge.From("owner", User.Type).Ref("pets").Unique()`


***   


## Entity 구조
* User
  * 필드: age, name
  * 관계
    1. `edge.To("pets", Pet.Type)` -> _1 User : M Pets_
    2. `edge.To("friends", User.Type)` -> _M User : M User_
    3. `edge.From("groups", Group.Type).Ref("users")` -> 
    4. `edge.From("manage", Group.Type).Ref("admin")`
* Pet
  * 필드: name
  * 관계
    1. `edge.To("friends", Pet.Type)` -> _M Pet : M Pet_
    2. `edge.From("owner", User.Type).Ref("pets").Unique()` -> _1 User : M Pets_
* Group
  * 필드: name
  * 관계
    1. `edge.To("users", User.Type)`
    2. `edge.To("admin", User.Type).Unique()`

## 쿼리 날리는 법
### findByName
`client.Group.Query().Where(group.Name("Github")).Only(ctx)`
* 쿼리 날리려면 _Query()_ 를 붙인 후에 
* 조건절 _Where()_ 을 쓰고 그 안에 상세 조건을 쓰면 됨
* findByName이니 name 컬럼이 Github인 것 하나를 찾고 싶다는 뜻이니까 _group.Name("Github")_ 
* findAll이 아니라 find니까 _Only()_ All이면 _All()_ 붙이면 됨.
죽고싶다