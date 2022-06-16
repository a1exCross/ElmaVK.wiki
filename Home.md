## Установка

```bash
go get github.com/a1exCross/ElmaVK
```
### Авторизация методом [AuthCodeFlow](https://dev.vk.com/api/access-token/authcode-flow-community)

```go
import "github.com/a1exCross/ElmaVK/oauth"
func main(){
        auth = oauth.AuthCodeFlow(oauth.AuthParams{
	   	Client_ID:    1234567,                                      // идентификатор приложения ВК
	   	Display:      oauth.Page,                                   // формат отображения страницы при авторизации
	   	Group_IDs:    []int{203374987},                             // идентификаторы групп
	   	Scope:        []oauth.Scope{oauth.Messages, oauth.Manage},  // разрешение прав при авторизации
	   	Redirect_URI: "https://1c6a-178-44-109-249.ngrok.io/token", // на данный адрес будет отправлен код доступа, необходимый для получения токена авторизации
	   	ClientSecret: "MlGb6nLlbUqV0K3xau4Q",// защищенный ключ приложения ВК
	}) 

//необходимо перенаправить пользователя по адресу в переменной auth.URL для авторизации

	group_tokens, _ := auth.GetToken(r.URL) //r.URL - URL, с кодом доступа, полученный после авторизации
}
```

### Авторизация методом [ImplictFlow](https://dev.vk.com/api/access-token/implicit-flow-user)

```go
import "github.com/a1exCross/ElmaVK/oauth"

func main(){
        url, err := oauth.ImplictFlow(oauth.AuthParams{
		Client_ID: 12344567,//идентификатор приложения ВК
		Display:   oauth.Page, // формат отображения страницы при авторизации
		Scope:     []oauth.Scope{oauth.Video},// разрешение прав при авторизации
	})

	if err != nil {
		log.Println(err)
	}
	fmt.Println(url) //сформированный URL для авторизациии
}
```

### [Отправка сообщений](https://dev.vk.com/method/messages.send)

``` go
import "github.com/a1exCross/ElmaVK/api"

func main(){
        var vk = api.Session("TOKEN")

        ids_response, id_response, err := vk.MessagesSend(api.MessagesSendParams{
		//UserID: 1234567, // идентификатор пользователя
		UserIDs:  []int{1234567}, // идентификаторы пользователей
		Message:  "message",
		RandomID: 0,
        })

        if ids_response.Response != nil {
        	log.Println("IDs Response:", ids_response.Response) //возвращается при передаче нескольких идентификаторов получателей
        } else if id_response.Response != 0 {
        	log.Println("ID Response:", id_response.Response) //возвращается при передаче одного идентификатора получателя
        }
}
```
#### Для отправки медиафайлов используется функция GetAttachments

``` go
import "github.com/a1exCross/ElmaVK/api"

func main(){
        var vk = api.Session("TOKEN")
        
	at, err := vk.GetAttachments(api.GetAttachmentsParams{
		FilePaths: []string{"path-to-file"},
		PeerID: 106988557, // идентификатор получателя
		OriginalPhoto: true, //загрузка фото без потери качества в виде документа
		OriginalVideo: true, //загрузка видео без потери качества в виде документа (для отправки видео требуется токен пользователя)
	})

	if err != nil {
		log.Println(err)
	}

        ids_response, id_response, err := vk.MessagesSend(api.MessagesSendParams{
		//UserID: 1234567, // идентификатор пользователя
		UserIDs:  []int{1234567}, // идентификаторы пользователей
		Message:  "message",
		RandomID: 0,
                Attachment: at, // отправка медиафайлов
        })

        if ids_response.Response != nil {
        	log.Println("IDs Response:", ids_response.Response) //возвращается при передаче нескольких идентификаторов получателей
        } else if id_response.Response != 0 {
        	log.Println("ID Response:", id_response.Response) //возвращается при передаче одного идентификатора получателя
        }
}
```
### [Удаление сообщения](https://dev.vk.com/method/messages.delete)
```go
import "github.com/a1exCross/ElmaVK/api"

func main(){
        var vk = api.Session("TOKEN")

        res_del, err := vk.MessagesDelete(api.MessagesDeleteParams{
		//MessageIDs: []int{id.Response[0].ConversationMessageID},
		//GroupID:      gr.Response[0].ID,
		DeleteForAll: false,
		PeerID:       id.Response[0].PeerID,
		//Cmids: ,
	})

	if err != nil {
		log.Println(err)
	}
}
```