# Setup

# Friends

# Tools & resources

## Data Model

Verzamelpagina - Tools

De individuele - Tool

Hier is het data model te zien voor een individuele tool. Die bestaat uit een - Name, Link, Image & Description.
![image](https://github.com/Tristandemuijnck/Wum/assets/64197688/87db3155-fa1f-425f-b382-f947812bc678)


## Slicemachine

### FetchLinks probleem

* niet mogelijk om met `fetchLinks` velden op te halen uit een slice.

![image](https://github.com/Tristandemuijnck/Wum/assets/64197688/fedbf1ce-1601-4525-9d70-5807d79a9ac6)


Tools Page met daarin een `UID` & een slice voor de content relationship
![image](https://github.com/Tristandemuijnck/Wum/assets/64197688/892e2fa5-037f-4c06-aa1a-6d22d3d3ce26)


## Uitleg van Joost - FetchLinks (eerste week)


# Nieuws
Op de nieuws site moet een chat te zien zijn met de laatst verzonden berichten in het Discord kanaal van FDND. Deze chat wordt uit het Discord kanaal gehaald met behulp van een bot. Aan deze bot zit vervolgens een API vast waar data uit te halen valt.

## Discord API
De nieuwspage wordt aangedreven door gegevens uit de Discord API. Om de discord API te gebruiken heb je een bot nodig die toegang heeft tot het lezen van messages binnen een kanaal/server. Toegang kan hierbij geregeld worden door middel van het geven van permissions aan de bot.

<img src="https://github.com/Tristandemuijnck/Wum/assets/43402897/813601ab-3786-4ccc-9453-08b62d6d4564" width=500>

<hr>

### Fetch data
Het fetchen van data verloopt als volgt:

```javascript
const botChannelMsg = 'https://discord.com/api/channels/1017100388324880465/messages?limit=10'

const messagesData = await fetch(botChannelMsg, {
        method: "GET",
        headers:{
            Authorization: `Bot ${bearerToken}`
        }
    })
```

De benodigde bearerToken is de key van de bot. Deze geeft toegang tot de endpoint data. Vervolgens wordt alle data omgezet naar json code.

```javascript
const msgs = await messagesData.json()
```

Nu ik alle benodigde data in json format heb, kan ik een object aanmaken met alle benodigde datavelden. 

```javascript
const allMessages = msgs.map(msg => {
        const d = new Date(msg.timestamp)
        let date =  d.getDate() + '-' + (d.getMonth() + 1) + '-' + d.getFullYear() + ' ' + d.getHours() + ':' + d.getMinutes()

        return {
            id: msg.id,
            content: msg.content,
            author: msg.author.username,
            name: msg.author.global_name,
            time: date
        }
    })
```

Om de data verder te sturen naar de page zelf gebruik ik ```return {page, allMessages }```
<hr>

### Display data
Het weergeven van de verzamelde data gaat via het data object. Deze wordt gemaakt in de `+page.server.js` file en doorgestuurd naar de `+page.svelte` file. 

Binnen +page.svelte splits ik het data object op in aparte stukken met hun eigen categorie. Zo heb ik data voor de algemene en inspiratie chat van Discord, maar ik heb ook alle codevragen in het object zitten.

Deze aparte stukken stuur ik vervolgens door naar hun eigen components:
```javascript
<ChannelText generalChannelMsg={data.allMessages} inspoChannelMsg={data.allInspo} />

<ChannelQuestion threads={data.allThreads}/>
```

Binnen de components verwerk ik de aangeleverde dat weer met een `each` loop.

```javascript
// Codevragen

<div class="channel-question-wrapper">
    {#each threads as thread}
        <div class="channel-question">
            <div class="question-top">
                <h3>{thread.title}</h3>
                <p>{thread.responses} reacties</p>
            </div>
            <div class="question-bottom">
                <p>{thread.time}</p>
                <img src="/icons/react.svg" alt="">
            </div>
        </div>
    {/each}
</div>
``` 
<hr>

```javascript
// General & Inspo chat
<div class="channel-text-wrapper" bind:this={generalChannel}>
    <!-- Loop through all messages -->
    {#each generalChannelMsg as msg}
        <div class="chat-msg">
            <div class="msg-info">
                {#if msg.name === null}
                    <p><span>{msg.author}</span> • {msg.time}</p>
                {:else}
                    <p><span>{msg.name}</span> • {msg.time}</p>
                {/if}
            </div>
            <div class="msg-text">
                <p>{msg.content}</p>
            </div>
        </div>
    {/each}
</div>
```