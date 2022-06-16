## Установка

```bash
go get github.com/a1exCross/ElmaVK
```
### Авторизация методом [AuthCodeFlow](https://dev.vk.com/api/access-token/authcode-flow-community)

```go
import "github.com/a1exCross/ElmaVK/oauth"

auth = oauth.AuthCodeFlow(oauth.AuthParams{
	   		Client_ID:    8117275,                                      // идентификатор приложения ВК
	   		Display:      oauth.Page,                                   // формат отображения страницы при авторизации
	   		Group_IDs:    []int{203374987},                             // идентификаторы групп
	   		Scope:        []oauth.Scope{oauth.Messages, oauth.Manage},  // разрешение прав при авторизации
	   		Redirect_URI: "https://1c6a-178-44-109-249.ngrok.io/token", // на данный адрес будет отправлен код доступа, необходимый для получения токена авторизации
	   		ClientSecret: "MlGb6nLlbUqV0K3xau4Q",// защищенный ключ приложения ВК
	   	}) 

//необходимо перенаправить пользователя по адресу в переменной auth.URL для авторизации

	group_tokens, _ := auth.GetToken(r.URL) //r.URL - URL, с кодом доступа, полученный после авторизации
```

### Авторизация методом [ImplictFlow](https://dev.vk.com/api/access-token/implicit-flow-user)

```go
import "github.com/a1exCross/ElmaVK/oauth"
url, err := oauth.ImplictFlow(oauth.AuthParams{
		Client_ID: 8117272,//идентификатор приложения ВК
		Display:   oauth.Page, // формат отображения страницы при авторизации
		Scope:     []oauth.Scope{oauth.Video},// разрешение прав при авторизации
	})
	if err != nil {
		log.Println(err)
	}
	fmt.Println(url) //сформированный URL для авторизациии
```