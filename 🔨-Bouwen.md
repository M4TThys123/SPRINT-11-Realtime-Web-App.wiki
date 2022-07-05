Hier zorgen  we ervoor dat de basis van het gebied van frontend om te implementeren , denk aan font size moet zijn leesbaar, toepassen van huisstijl , contrast  en UX goed ervaring mee.we hebben  aandacht geven aan maken om te  de gebruikers altijd weten wat is er gebeurt en op hoogte blijven bijvoorbeeld; gebruiken Nickname voor users en de tijd van de bericht 

## 🔌 Socket.IO
Deze npm package is de basis van onze opdracht. Doormiddel van Socket.io, hebben wij een chat room gerealiseerd waarbij je live kunt chatten met meerder devices in realtime. Deze chatroom verdoet ook aan de huisstijl van onze opdracht gever.

## Code
### login bij name
Hier moet  de user nickname gebruiken mo de chat app kan gebruiken 
```javascript

//  Login bij name
loginForm.addEventListener('submit', (e) => {
    e.preventDefault()
    const name = nameInput.value
    login(name)
    // Remove the login form and
    // show the chat message form
    // loginForm.remove()
    LoginContainer.remove()
    messageForm.classList.remove('hidden')
})

```
### Broadcast
Hier hebben we Broadcast om te sturen messages voor iedereen behalve sender 

```javascript
socket.on('msg', (message) => {
        // Broadcast to everyone else (except the sender)
        socket.broadcast.emit('msg', {
            from: users[socket.id],
            message: message
        })
        // Send back the same message to the sender
        socket.emit('msg', {
            from: users[socket.id],
            message: message
        })
        // You could just do: io.emit('msg', ...)
        // which will send the message to all, including
        // the sender.

    })
```
