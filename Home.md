Welcome to the performance-matters-performance-audit wiki!

## 🔬 Performance audit onderzoek 25-4-22

Voor deze opdracht heb ik een performance audit gedaan op de site van [Pathe!](https://www.pathe.nl/). Ik heb een performance audit gedaan om te kijken welke verbeteringen gedaan kunnen worden op deze website. Mijn bevindingen heb ik gedocumenteerd in deze wiki.

### Resultaat performance audit:
<img width="800" alt="Schermafbeelding 2022-04-25 om 12 21 35" src="https://user-images.githubusercontent.com/90189750/165070788-d703ab13-a2bf-4166-b227-29878b90d20e.png">

Uit de performance audit is gekomen dat website van pathe op de volgende punten laag gescoord heeft:

- FCP (First Contentful Paint)
- SI ( Speed index)
- LCP (Largest Contentful Paint)

Punten waar de site wel goed op scoort:

- TTI (Time to Interactive)
- TBT (Total Blocking Time)
- CLS (Cumulative Layout Shift)

## Verbeteringen

### FCP

FCP meet hoe lang het duurt voor de browser om het eerste deel van de DOM content te renderen nadat een een gebruiker navigeert naar jou pagina. Images, non-white <canvas> elements, and SVGs worden gezien als DOM content.
De volgende dingen kunnen gedaan worden om dit te verbeten:
- Reduce unused CSS 

  Verminder ongebruikte CSS om bytes te verminderen die worden consumed bij de network activity 

- Eliminate render-blocking resources
 


