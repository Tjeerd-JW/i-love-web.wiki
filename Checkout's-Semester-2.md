# 2-2-2026

* Hoe link je bestanden vanuit je public map
> /
* Wanneer moet je je server herstarten
> Als je dingen verandert
* Wat moet je doen om je server te herstarten?
> npm start
* Heb je syntax highlighting voor liquid aanstaan?
> Ja via een extention
* Hoe open je een terminal met je keyboard?
> control c
* Wat staat er in je node modules map?
> Node js installs
* welke liquid files heb je al gebruikt?
> server.js, index.liuid


# 4-2-2026

* Hoe zou je liquid omschrijven?
taal voor om dynamische websites te maken die server side runnen
* Wat kun je met liquid filters?
data filteren
* kun je liquid code in de browser zien als je html broncode bekijkt?
nee
* waar wordt liquid code uitgevoerd?
server
* waar wordt html uitgevoerd?
client
* wat is een route?
geeft aan waar de file zich bevindt
* wat hebben routes met bestandsnamen te maken?
in deroute staat de bestandsnaam
* kun je in je browser zien welke bestandsnamen je voor views hebt gebruikt? kon dat vorige semester wel?
nee, ja.
* wat doet json parse?
Maakt van een string een json zodat je hem kan gebruiken

# 11-2-2026
* Wat is een query paramater?
Details over wat je precies uit de api wil hebben
* op wat voor soort data kun je for loops gebruiken?
arrays
* Welke liquid tags ken je inmiddels?
assign, for, if
* Wat versta jij onder url design en nette urls?
net is geen directx tekst er in
* wat vind je lelijke urls?
directx tags ering waardoor het niet super leesbaar is


# 16-2-2026

*Leg je tekening over HTTP en hoe de browser in jouw project communiceert.
<img width="3060" height="4080" alt="afbeelding" src="https://github.com/user-attachments/assets/21407c0d-882d-4e17-9bd3-547da4c8d475" />
De pc doet een request aan de server, de server doet een request aan directus directus reageert op de server en de server stuurt html naar de pc.
*`app.get('/person/:id', async function (request, response) {
  const personDetailResponse = await fetch('https://fdnd.directus.app/items/person/' + request.params.id)
  const personDetailResponseJSON = await personDetailResponse.json()
  response.render('person.liquid', { person: personDetailResponseJSON.data})
})
`
hier vraag ik een specefiek persoon op uit de database en render zijn content in op een pagina.
*`app.post('/comments', async function (request, response) {
  await fetch('https://fdnd.directus.app/items/messages', {
    method: 'POST',
    body: JSON.stringify({
      for: 'Team Delight',
      text: request.body.comments,
      from: request.body.from
    }),
    headers: {
      'Content-Type': 'application/json;charset=UTF-8'
    }
  })
  response.redirect(303, '/comments')
})`

Hij kijkt naar de gegevens uit de form en zet die naar de database door.

# 4-3-2026

* Leg de termen voor de javascript object notation in je eigen woorden uit
1. object
> Ding met dingen erin
2. array 
> lijst dingen
3. key
> Gebruik om object te kunnen navigeren
4. Value
> waarde van een int, string, boolean
5. string
> stukje tekst
6. number
> nummer int
7. boolean
> waar of niet waar
8. null
> isn niks maar niet undefined

* Screenshot  de json van jouw project en schrijf hier de termen bij iemand anders verbeterd met rode pen
<img width="1906" height="444" alt="afbeelding" src="https://github.com/user-attachments/assets/17c25c61-aa8e-4198-84a1-240ccd84b56d" />



leg deze abstracte termen uit
1. nested
> data in data
2. schema
3. parse
verander naar json
4. serialize
verander naar string
5. encode
zelfde als serialize
6. decode
zelfde als parse
7. payload
data die je mee stuurt met een request of response
8. api
application programming interface
9.request
vraag aan de api
10. response
antwoord api

# 9-3-2026

* Waar leg jij de grens qua nette url's ontwerpen?
> Id's mogen zolang het alleen nummers zijn en niet te lang
* Wat heeft het driestappenplan te maken met server side rendereing
> Stappen zijn soort gelijk aan de renderen
* Welke van de drie manieren van routes aanmaken heb je al gebruikt?
> met parameters
* Wat zou je in jouw project nog anders dan html als response kunnen geven
> Afbeeldingen, json
* Wat moet een goede 404 pagina volgens jou bevatten?
> groot 404 en knop om terug te gaan naar vorige pagina of home pagina
* Welke bron ga je raadplegen om meer over regular expresiion te leren?
> stack overflow en de docs

11-3-2026
* Welke notatie gebruik jij in je project om data te halen uit directus?
Json notatie array, array notatie? neem een voorbeeld over uit je code en probeer de notatie in je eigen woorden uit te leggen.
ik gebruik array notatie voor de filters
```   
const candidateParams = new URLSearchParams( {
      'filter[title]': request.params.name
   })
   const candidateResponse = await fetch(apiURL + 'nominations?' + candidateParams)
   const candidateResponseJSON = await candidateResponse.json()
```
hier haal ik specefieke data van 1 persoon op om te weergeven op de pagina
* Hoeveel expirimenten met de query parameter in directus heb je kunnen maken?
> alle directus filters
* Hoeveel van de 51 liquid filters heb je gebruikt ?
> date, uppercase, escape en nog wat anderen.

# 16-3-2026

* hoe lang deed je vandaag over een low fi schets maken van de post inter actie?
ongeveer ~20min
* hoe lang ga je doen over de wireflow
ook weer 20 minutjes
* hoe lang over bouwen html
geen idee nog

# 23-3-2026

*Welke enhancement strats zijn er en welke heb je al gebruikt?
> @supports, JS fallback, cascade, html elements, polyfill. ik heb tot nu toe alleen @support gebruikt
*welk ui componont ga je woensdag besprken en welke volgende week?
> de slider en daarna carousel 
* onderzoek uit je project drie css technieken waar je over twijfelt
>

# 20-05-2026

*View transition
> Maakt 2 screenshots en laat ze in elkaar overlopen
*scroll driven animation
> Gebruikt de scrollbar of view om de procent te berekenen van de keyframe
