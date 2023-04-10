# Analyseren
Bij de start van deze sprint kreeg ik de keuze uit twee user-stories. Mijn [user-story](https://github.com/fdnd-agency/visual-thinking/issues/8) voor deze sprint is: "Als docent wil ik een reactie kunnen schrijven op een werkvorm zodat ik zelf kan aangeven wat ik de toegevoegde waarde vind van een werkvorm".
In de vorige sprint heb ik al met de API van Visual Thinking gewerkt, dus daar hoefde ik me niet veel meer in te verdiepen. Waar ik wel veel naar heb gekeken om te kijken hoe het werkt is het POST-gedeelte van de API. 

# Ontwerpen


## Schetsen progressive enhancement
![IMG_9918](https://user-images.githubusercontent.com/112855849/227917696-c9260ea5-39dc-4c9b-b0aa-36b3b50286b7.jpg)
![IMG_9919](https://user-images.githubusercontent.com/112855849/227917685-4cdfaa77-0e97-4017-b9f4-603a0c213e25.jpg)


## Code/designreviews
![IMG-9932](https://user-images.githubusercontent.com/112855849/230350179-b19469be-4804-4d9c-8a57-2f51470d4450.JPG)
### Prensentatie geven
![e8a52522-1b37-43f6-97ca-8b77d83015d1](https://user-images.githubusercontent.com/112855849/230350186-5247e780-aace-4bfd-9a7c-5545f4b1f2bb.JPG)




# Bouwen
Ik liep tijdens het bouwen aan tegen een probleem aan met wat tekst. De titels boven de werkvormen liepen door en paste soms niet goed in beeld. Nadat ik Justus hoorde praten over een CSS-functie om tekst perfect op elementen te passen ging ik op internet zoeken. Uiteindelijk kwam ik uit op dit artikel. Ik denk niet dat dit hetzelfde is waar hij het over had, maar het werkte prima.

[s://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Text/Wrapping_Text](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Text/Wrapping_Text)

```css
.method-title {
  inline-size: 25rem;
  overflow-wrap: break-word;
  hyphens: auto;
  text-align: center;
  font-family: var(--header-font);
  font-size: 1.777rem;
  font-weight: 800;
}
```

![image](https://user-images.githubusercontent.com/112855849/225748482-aa3da899-c289-4f1f-bbf9-57443b3d2a72.png)

## Post
```js
server.post("/method/:slug/form", (request, response) => {
  const baseurl = "https://api.visualthinking.fdnd.nl/api/v1/";
  const url = `${baseurl}comments`;

  postJson(url, request.body).then((data) => {
    if (data.success) {
      response.redirect(
        "/method/" + request.params.slug + "?methodPosted=true"
      );
    } else {
      response.redirect(
        "/method/" + request.params.slug + "?methodPosted=false"
      );
    }
  });
});

```


## Eerste moment dat post het deed.
Ik heb lang geworsteld met de post-functie. Na dagenlang proberen en kijken hoe anderen het deden lukte het me. Mijn grootste houvast tijdens het maken van de post en de bijbehorende form was de wiki van Marco: https://github.com/kosterm14/the-web-is-for-everyone-interactive-functionality/wiki/Bouwen#post.
![image](https://user-images.githubusercontent.com/112855849/229599769-736e5cad-6243-418d-a7aa-ee69a554a308.png)

## Hulp van Koop en Suus
### parentNode
Ik heb ongeveer een week geworsteld met het maken van een javascript-interactie. Koop vertelde me dat ik 'parentNode' en 'this' moest gebruiken in mijn javascript. Na een paar dagen proberen kreeg ik het eindelijk voor elkaar. Toen ik dit klaar had vroeg ik aan Cyd of ik het achteraf slimmer had kunnen doen, en dat kon ook; ik had 'this' niet nodig en kreeg het ook voor elkaar met alleen parentNode.
![IMG-9878](https://user-images.githubusercontent.com/112855849/229762571-2b96edf6-fa8b-4db7-9950-2f755d9557d1.jpg)

### Dynamic links met API
Toen ik bij Suus om hulp vroeg bij de postfunctie wees ze mij erop dat ik geen werkende detailpages had. Ze had me geholpen om mijn index.js op orde te krijgen zodat ik met behulp van de Visual Thinking-API veranderende links kon maken zodat je vanuit het overzicht bij de juiste detailpage komt.
![IMG-9903](https://user-images.githubusercontent.com/112855849/229762581-f79c9809-a570-41b6-907a-b4b9fe6f3f1f.jpg)



# Integreren
Ik heb de site gepubliceerd met cyclic.sh.

# Testen
## Lighthouse en accessibility
![image](https://user-images.githubusercontent.com/112855849/225868321-e4be96fa-caa7-4b4c-8b4c-aca62dbffe18.png)

Naast de lighthouse-test heb ik ook gecheckt of de pagina navigeerbaar is met de tab-knop. Dat is het 100%.

## Testen met bijzondere devices
Tijdens een van de code/designreviews gingen we onze sites testen met bijzondere devices. Ik had getest met een Microsoft Surface. Het eerste wat ik merkte is dat de site niet responsive was, dit had ik later gefixt door middel van media queries:
```css
@media only screen and (max-width: 1330px) {
  .layout {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media only screen and (max-width: 900px) {
  .layout {
    grid-template-columns: repeat(1, 1fr);
  }
}
```
Wat ik ook realiseerde is dat mijn hele homepagina vol met images stond. Dit was geen probleem voor mijn laptop op schoolwifi, maar voor een ouder device op een langzamer netwerk zorgt dit al snel voor problemen. Na de test drong het belang voor placeholders, alts en titels boven de werkvormer extra goed tot me door.

![IMG_9928 (1)](https://user-images.githubusercontent.com/112855849/230619105-ff5767d4-bac4-430e-bbc1-654260cfae86.jpg)
