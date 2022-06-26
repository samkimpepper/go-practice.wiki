죽겠다.

## 설치
```
go get github.com/gofiber/jwt/v3
go get github.com/golang-jwt/jwt/v4
```

## 프로젝트 구조
│  go.mod
│  go.sum
│  main.go
│
├─controller
│      user_controller.go
│
├─dto
│      user_dto.go
│
├─ent
│  ├─schema
│         note.go
│         user.go
│
├─errors
│      custom_error.go
│
├─repository
│      repository.go
│      user_repository.go
│
└─routes
        user_route.go
이게 최선일까?

## Entity(Model)
엔티티라 해야할지 모델이라 해야할지... 아무튼 User Model은 이렇다.
**/ent/schema/user.go**
```go
package schema

import (
	"time"
	"entgo.io/ent"
	"entgo.io/ent/schema/edge"
	"entgo.io/ent/schema/field"
	"github.com/google/uuid"
)

// User holds the schema definition for the User entity.
type User struct {
	ent.Schema
}

// Fields of the User.
func (User) Fields() []ent.Field {
	return []ent.Field{
		field.UUID("id", uuid.UUID{}).Default(uuid.New),
		field.String("email").Unique(),
		field.String("nickname"),
		field.String("password").Sensitive(),
		field.Bool("is_activated").Default(true),
		field.Time("created_at").Default(time.Now),
	}
}

// Edges of the User.
func (User) Edges() []ent.Edge {
	return []ent.Edge{
		edge.From("notes", Note.Type).Ref("users"),
	}
}
```
* id는 선언 안 해도 ent에서 bigint형으로 자동으로 만들어주긴 하는데 그냥 불안해서 uuid로 정의.
* 비밀번호는 스프링처럼 BCryptPasswordEncoder 같은 거 있나 찾아봤는데 뒤에 _Sensitive()_ 붙이면 되는 듯. 근데 이걸로 되나 싶다.. 괜찮겠지?
* 그리고 구글 독스 같은 거 만들어볼 생각이라 일단 Note 외래키로 뒀음. 

## DTO
**/dto/user_dto.go
```go
package dto

type UserRegisterInput struct {
	Email       string `json:"email"`
	Nickname    string `json:"nickname"`
	Password    string `json:"password"`
	IsActivated bool   `json:"isActivated"`
}

type UserLoginInput struct {
	Email    string `json:"email"`
	Password string `json:"password"`
}
```
* 자바에서 하던 그대로 함. 딱히 할 말이 없다.

## Route
**/routes/user_route.go**
```go
package routes

import (
	"go-second/controller"

	"github.com/gofiber/fiber/v2"
	jwtware "github.com/gofiber/jwt/v3"
)

func UserRoutes(app *fiber.App) {
	userCtr := &controller.UserController{}
	userCtr.NewUserController()

	app.Post("/user/register", userCtr.RegisterUser)
	app.Get("/user/info", userCtr.GetMyInfo)

	// login JWT
	app.Post("/user/login", userCtr.LoginUser)
	app.Use(jwtware.New(jwtware.Config{
		SigningKey: []byte("secret"),
	}))

}
```
* 컨트롤러에서 요청 uri까지 정의할까 했는데 스프링에서처럼 uri를 한 눈에 볼 수 있는 게 아니라(어노테이션이 노란색이라는 터무니없는 이유) uri만 라우팅하는 파일을 따로 만듦. 
* 함수 맨 위의 두 줄은 컨트롤러 생성자 호출하는 코드.
* app.Post 아래에 app.Use 부분은 무슨 역할을 하는지 모르겠다. 그냥 복붙했는데. 내일 찾아봐야겠다.

## Controller
**/controller/user_controller.go**
```go
package controller

import (
	"log"
	"time"

	"github.com/gofiber/fiber/v2"

	"go-second/dto"
	"go-second/ent"
	"go-second/repository"

	"github.com/golang-jwt/jwt/v4"
)

type UserController struct {
	Db   *ent.Client
	repo repository.UserRepository
}

func (ctr *UserController) NewUserController() {
	ctr.Db = repository.NewRepository()
	ctr.repo = repository.NewUserRepository(ctr.Db)
}

// Post /user/register
func (ctr *UserController) RegisterUser(c *fiber.Ctx) error {
	inputUser := &dto.UserRegisterInput{}

	if err := c.BodyParser(inputUser); err != nil {
		log.Fatalf("BodyParser error: %v\n", err)
		return c.Status(fiber.StatusBadRequest).JSON(fiber.Map{
			"error": true,
			"msg":   err.Error(),
		})
	}

	userRepository := repository.NewUserRepository(ctr.Db)

	savedUser, err := userRepository.Save(inputUser)
	if err != nil {
		log.Fatalf("save error: %v\n", err)
		return c.Status(fiber.StatusBadRequest).JSON(fiber.Map{
			"error": true,
			"msg":   err.Error(),
		})
	}
	log.Printf("%v\n", savedUser)

	return c.SendStatus(fiber.StatusCreated)
}

// Post /user/login
func (ctr *UserController) LoginUser(c *fiber.Ctx) error {
	inputUser := &dto.UserLoginInput{}
	if err := c.BodyParser(inputUser); err != nil {
		log.Fatalf("BodyParser error: %v\n", err)
		return c.Status(fiber.StatusBadRequest).JSON(fiber.Map{
			"error": true,
			"msg":   err.Error(),
		})
	}

	if err := ctr.repo.LoginUser(inputUser); err != nil {
		return errorMessage(c, err)
	}

	claims := jwt.MapClaims{
		"name":  inputUser.Email + inputUser.Password,
		"admin": false,
		"exp":   time.Now().Add(time.Hour * 72).Unix(),
	}

	// Create token
	token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)

	encodedToken, err := token.SignedString([]byte("secret"))
	if err != nil {
		return c.SendStatus(fiber.StatusInternalServerError)
	}

	return c.JSON(fiber.Map{"token": encodedToken})
}

// Get /user/info
func (ctr *UserController) GetMyInfo(c *fiber.Ctx) error {

	return c.SendStatus(fiber.StatusCreated)
}

func errorMessage(c *fiber.Ctx, err error) error {
	log.Fatalf("error: %v\n", err)
	return c.Status(fiber.StatusBadRequest).JSON(fiber.Map{
		"error": true,
		"msg":   err.Error(),
	})
}
```
* `UserController` struct를 정의함. 내부 필드 Db는 DB와의 커넥션이고 repo는 DB에 쿼리 날리는 부분 맡아주는 UserRepository.
* `NewUserController()` 이름에서 알 수 있듯 생성자 함수. 아 힘들다 내일 쓸래 ㅋㄴ렁맺ㄴ추ㅡㅋㅁ니ㅏ

