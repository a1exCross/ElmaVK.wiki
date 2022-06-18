### Автоматическая настройка Callback API
```go
import (
        "github.com/a1exCross/ElmaVK/api"
        "github.com/a1exCross/ElmaVK/callback"
)

func main(){
        var vk = api.Session("TOKEN")

        clbck := callback.New(vk)

	clbck.Title = "GroupTitle"                                  //название группы
	clbck.URL = "https://1c6a-178-44-109-249.ngrok.io/callback" //адрес, на который будут приходить уведомления

	clbck.Functions = callback.FuncList{       //список callback функций для отслеживания определенных событиый
		NewMessage:         MessageFromUser,
		MessageReply:       MessageFromGroup,
		MessageEdit:        MessageEditt,
		MessageTypingState: MessageTypingStatee,
		MessageAllow:       MessageAlloww,
		MessageDeny:        MessageDenyy,
		MessageEvent:       MessageEventt,
	}

	clbck.Settings = append(clbck.Settings, callback.MessageEdit, callback.MessageNew, // типы отслеживаемых событий
		callback.MessageReply, callback.MessageAllow, callback.MessageDeny, callback.MessageTypingState, callback.MessageEvent) 

	go func() { 
                //автоматическая настройка Callback API (рекомендованый метод, т.к. процесс происходит без вмешательства пользователя)
		_, err := clbck.AutoConnect()  

		if err != nil {
			log.Println(err)
		}
	}()
}
```

### [Получение кода для потверждения сервера](https://dev.vk.com/method/groups.getCallbackConfirmationCode)
```go
import (
        "github.com/a1exCross/ElmaVK/api"
        "github.com/a1exCross/ElmaVK/callback"
)

func main(){
        var vk = api.Session("TOKEN")

        clbck := callback.New(vk)

	clbck.Title = "GroupTitle"                                  //название группы
	clbck.URL = "https://1c6a-178-44-109-249.ngrok.io/callback" //адрес, на который будут приходить уведомления

	clbck.ConfirmationKey, _ = vk.GetConfirmaionKey(group_id)
}
```

### [Получение списка подключенных серверов к Callback API](https://dev.vk.com/method/groups.getCallbackServers)
```go
import (
        "github.com/a1exCross/ElmaVK/api"
        "github.com/a1exCross/ElmaVK/callback"
)

func main(){
        var vk = api.Session("TOKEN")

	servers, _:= Vk.GetCallbackServers(group_id)
}
```

### [Добавление информации о новом сервере в настройки Callback API](https://dev.vk.com/method/groups.addCallbackServer)
```go
import (
        "github.com/a1exCross/ElmaVK/api"
        "github.com/a1exCross/ElmaVK/callback"
)

func main(){
        var vk = api.Session("TOKEN")

        clbck := callback.New(vk)

	clbck.Title = "GroupTitle"                                  //название группы
	clbck.URL = "https://1c6a-178-44-109-249.ngrok.io/callback" //адрес, на который будут приходить уведомления

	u, _:= clbck.BuildRequestAddCallbackServer() //создание запроса дл

        res, _:= clbck.Vk.AddCallbackServer(u) //вернет id сервера
}
```

### [Добавление информации о новом сервере в настройки Callback API](https://dev.vk.com/method/groups.addCallbackServer)
```go
import (
        "github.com/a1exCross/ElmaVK/api"
        "github.com/a1exCross/ElmaVK/callback"
)

func main(){
        var vk = api.Session("TOKEN")

        clbck := callback.New(vk)

	clbck.Title = "GroupTitle"                                  //название группы
	clbck.URL = "https://1c6a-178-44-109-249.ngrok.io/callback" //адрес, на который будут приходить уведомления

	u, _:= clbck.BuildRequestAddCallbackServer() //создание запроса дл

        res, _:= clbck.Vk.AddCallbackServer(u) //вернет id сервера
}
```

### [Удаление информации о сервере из настройки Callback API](https://dev.vk.com/method/groups.deleteCallbackServer)
```go
import (
        "github.com/a1exCross/ElmaVK/api"
        "github.com/a1exCross/ElmaVK/callback"
)

func main(){
        var vk = api.Session("TOKEN")

	res, _ := Vk.DeleteCallbackServer(CreatorID, ID) // идентификатор сообщества и идентиифкатор сервера соответственно
}
```

### [Добавление информации о новом сервере в настройки Callback API](https://dev.vk.com/method/groups.addCallbackServer)
```go
import (
        "github.com/a1exCross/ElmaVK/api"
        "github.com/a1exCross/ElmaVK/callback"
)

func main(){
        var vk = api.Session("TOKEN")

	res, _ = vk.SetCallbackSettings(api.CallbackSettings{
		GroupID: 12345, 
		ServerID: 678, 
		CallbackEventSettings: api.CallbackEventSettings{ //настройки событий сообщества 
			MessageNew: true, // получать оповещения при поступлении нового сообщения
			MessageEdit: true, // получать оповещения при редактировании сообщения
		},
	})
}
```