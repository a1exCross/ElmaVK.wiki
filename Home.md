## Установка

```bash
go get github.com/a1exCross/ElmaVK
```
### Авторизация методом [AuthCodeFlow](https://dev.vk.com/api/access-token/authcode-flow-community)

### Получение информации о текущей группе
```go
auth = oauth.AuthCodeFlow(oauth.AuthParams{
	   		Client_ID:    8117275,                                      // идентификатор приложения ВК
	   		Display:      oauth.Page,                                   // формат отображения страницы при авторизации
	   		Group_IDs:    []int{203374987},                             // идентификаторы групп
	   		Scope:        []oauth.Scope{oauth.Messages, oauth.Manage},  // рарещение прав при авторизации
	   		Redirect_URI: "https://1c6a-178-44-109-249.ngrok.io/token", // на данный адрес будет отправлен код доступа, необходимый для получения токена авторизации
	   		ClientSecret: "MlGb6nLlbUqV0K3xau4Q",
	   	}) // защищенный ключ приложения ВК

```