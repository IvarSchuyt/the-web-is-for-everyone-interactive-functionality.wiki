# Analyseren
Ik zit weer bij de zelfde opdrachtgever als vorige sprints: Visual Thinking. We kregen de eerste dag uitleg over de drie user-stories die we konden gaan maken. Ik koos voor precies dezelfde die ik voorheen had gemaakt, dus ik gebruik veel van dezelfde ontwerpbeslissingen en ook de oude debriefing.

# Ontwerpen
Ik heb tijdens het bouwen de living styleguide en mijn oude website gebruikt als voorbeeld om na te bouwen.
(schetsen voor interactie)
(prototype figma)

https://www.figma.com/proto/BcmZb4clafkTX1UM1GN3F2/Prototype-v3-Visual-Thinking-in-het-HBO?node-id=21-995&starting-point-node-id=21%3A995&scaling=scale-down

(oude website)

https://ivarschuyt.github.io/fix-the-flow-interactive-website/

(living styleguide)

https://sg.vt.student.fdnd.nl/html/headings.html


## Schetsen progressive enhancing
![IMG_9919](https://user-images.githubusercontent.com/112855849/227917685-4cdfaa77-0e97-4017-b9f4-603a0c213e25.jpg)
![IMG_9918](https://user-images.githubusercontent.com/112855849/227917696-c9260ea5-39dc-4c9b-b0aa-36b3b50286b7.jpg)



# Bouwen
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

## Eerste moment dat post het deed.
![image](https://user-images.githubusercontent.com/112855849/229599769-736e5cad-6243-418d-a7aa-ee69a554a308.png)

## Hulp van Koop en Suus
![IMG-9878](https://user-images.githubusercontent.com/112855849/229762571-2b96edf6-fa8b-4db7-9950-2f755d9557d1.jpg)
![IMG-9903](https://user-images.githubusercontent.com/112855849/229762581-f79c9809-a570-41b6-907a-b4b9fe6f3f1f.jpg)



# Integreren
Ik heb de site gepubliceerd met cyclic.sh.

# Testen
(Lighthouse)

![image](https://user-images.githubusercontent.com/112855849/225868321-e4be96fa-caa7-4b4c-8b4c-aca62dbffe18.png)

Issues
Responsive
