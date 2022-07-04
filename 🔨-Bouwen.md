Hier zorgen  we ervoor dat de basis van het gebied van frontend om te implementeren , denk aan font size moet zijn leesbaar, toepassen van huisstijl , contrast  en UX goed ervaring mee.we hebben  aandacht geven aan maken om te  de gebruikers altijd weten wat is er gebeurt en op hoogte blijven bijvoorbeeld; gebruiken Nickname voor users en de tijd van de bericht 

## Code
### login bij ame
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