# Setup

# Friends

Op de vriendenpagina (index) zijn alle members van de squad te zien. 

![Schermafbeelding 2023-09-22 om 11 10 54](https://github.com/Tristandemuijnck/Wum/assets/89298385/7feec824-77d7-4c5f-93a6-c93481bb6b02)

## Scroll-driven animation

Voor de members heb ik gebruik gemaakt van de scroll-driven animation API, gebaseerd uit de bron de we uit het gastcollege van Martijn 
Hieruit heb ik voor het reveal effect gekozen. 

```css
	/* Keyframe Reveal effect */
		.revealing-member {
			/* Create View Timeline */
			view-timeline-name: --revealing-image;
			view-timeline-axis: block;

			/* Attach animation, linked to the  View Timeline */
			animation: linear reveal both;
			animation-timeline: --revealing-image;

			/* Tweak range when effect should run*/
			animation-range: entry 10% cover 40%;
		}
```

De keyframes die het effect mogelijk maakt

```css
		@keyframes reveal {
			from {
				opacity: 0;
				clip-path: inset(45% 20% 45% 20%);
			}
			to {
				opacity: 1;
				clip-path: inset(0% 0% 0% 0%);
			}
		}
```

Probeer het zelf:
https://wum.vercel.app/

**Let op:** Het effect werkt alleen op de volgende browsers:
* Chrome
* Edge

https://caniuse.com/?search=view-timeline


# Tools & resources

Op de tools en resources page vind je handige websites voor het maken van leuke dingen. Deze pagina bevat een simpel data model waarmee deze 'cards' gebouwd worden. 

## Data Model

In dit data model zijn er 5 belangrijke velden.

* Name
* Link (url)
* Image 
* Description
* Content Relationship


|<img src="https://github.com/Tristandemuijnck/Wum/assets/64197688/4659be50-61d5-447f-8cda-b30b948b0813" width="500">|<img src="https://github.com/Tristandemuijnck/Wum/assets/64197688/6cc5864c-5207-4f26-89be-17b97940e11a" width="500">  |
|:---:|:---:|
| Hier is het data model te zien voor een individuele tool. | Met het `Content Relationship` veld kunnen we velden koppelen.  |

| <img src="https://github.com/Tristandemuijnck/Wum/assets/64197688/892e2fa5-037f-4c06-aa1a-6d22d3d3ce26" width=500> |
|:---:|
| Custom type voor de 'tools' - UID + Slice | 



## Slicemachine

### FetchLinks probleem

Bij het ophalen van de 'Nested' data uit Prismic a.d.v. `Content Relationship` moesten wij `fetchLinks` gebruiken. Dit heb je nodig om velden uit een ander document op te halen.

Na veel error met het fetchen van deze data kwamen we op een flink knelpunt. De velden die in een slice staan kunnen niet worden opgehaald met Fetchlinks
* niet mogelijk om met `fetchLinks` velden op te halen uit een slice.


| <img src="https://github.com/Tristandemuijnck/Wum/assets/64197688/fedbf1ce-1601-4525-9d70-5807d79a9ac6" width=500> |
|:---:|
|  Data model - ToolInfo |


### Oplossing fetchLinks probleem

De oplossing voor het bovenstaande probleem was om ons hele data model te herconstrueren. Dit hebben we met zijn alle overlegd en snel aangepast. Aangezien fetchLinks geen velden in slices kan fetchen, werkte ons data model niet. Door de slice - waarin alle ToolInfo stond -  weg te halen en de velden in de 'static zone' aan te maken in Slicemachine, was het mogelijk om de data te fetchen met fetchLinks. 

Daarna konden we met deze regel:

```js
const page = await client.getByUID('tools', 'tools', {'fetchLinks': ['tool.name', 'tool.link', 'tool.visual', 'tool.description']});
```

Alle benodige velden ophalen uit het geselecteerde document.

Verder hebben we deze kennis met elkaar gedeeld zodat we dit probleem kunnen tackelen in de toekomst.

### Slice code implementatie

In de slice een [stukje code](https://github.com/Tristandemuijnck/Wum/blob/8f1590561141d7943a6359a6b86a7675f13a18c4/src/lib/slices/SingleTool/index.svelte#L6-L24) schrijven om de data in HTML om te toveren.

```js
<section data-slice-type={slice.slice_type} data-slice-variation={slice.variation}>
	<section class="article-wrapper">
		{#each slice.items as item}
		<article class="section-item">
			<a href="{item.tool.data.link.url}" target="_blank">
				<div class="img-wrapper">
					{#if item.tool.data.visual}
						<img class="img-prismic" src="{item.tool.data.visual}" alt="">
					{:else}
						<img class="img-fallback" src="/img/logo.svg" alt="">
					{/if}
				</div>
				<h3 class="tool-title">{item.tool.data.name}</h3>
				<p class="tool-description"><em>{item.tool.data.description}</em></p>
			</a>
		</article>
		{/each}
	</section>
</section>
```
<hr>

## Uitleg van Joost - FetchLinks (eerste week)

In de eerste week waren wij al volop bezig met deze complexe materie, en waren wij al benieuwd naar de fetchLinks methode. Joost heeft ons hier een korte uitleg over gegeven en aan de hand van zijn voorbeeld hebben wij dit werkend gekregen.

<hr>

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