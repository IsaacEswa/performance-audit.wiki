# Google Chrome Lighthouse test
Ik ga [Anders B.V.](https://anderslogistics.nl) testen, deze website heb ik zelf gemaakt met WordPress en Elementor. Ik was benieuwd wat de score zou zijn van mijn eigengemaakte website, wat er wel goed gaat en wat niet.

Anders BV is een transportbedrijf voor het ophalen en transporteren van uw grondstoffen in de wegenbouw.

## Mobiel
<img width="1180" height="664" alt="image" src="https://github.com/user-attachments/assets/0dc6d306-ca9b-498f-8440-bb38bb785b5e" />

### Diagnostische gegevens
1. Beperk niet-gebruikte css
> Er wordt meer CSS geladen dan nodig is. De website downloadt styles die niet op deze pagina worden gebruikt. [Docs](https://developer.chrome.com/docs/lighthouse/performance/unused-css-rules?utm_source=lighthouse&utm_medium=devtools&hl=nl)

2. Verklein de css
> CSS files zijn groter dan nodig omdat er nog witruimte, comments en onnodige code in staan. [Docs](https://developer.chrome.com/docs/lighthouse/performance/unminified-css?hl=nl)

3. Beperk niet-gebruikt JavaScript
> Er wordt JavaScript geladen dat niet gebruikt wordt op deze pagina. [Docs](https://developer.chrome.com/docs/lighthouse/performance/unminified-javascript?hl=nl)

4. Primaire threadbewerkingen minimaliseren
> De main thread / hoofddraadwerk is de "hoofdrekenkracht" van de browser. Als daar te veel tegelijk gebeurt, wordt je site langzaam en haperend. [Docs](https://developer.chrome.com/docs/lighthouse/performance/mainthread-work-breakdown?hl=nl)

5. Niet-samengestelde animaties vermijden
> Sommige animaties zijn zwaar voor de browser. [Docs](https://developer.chrome.com/docs/lighthouse/performance/non-composited-animations?hl=nl)

6. Lange taken in de primaire thread vermijden
> De browser is te lang bezig met 1 taak (bijv. zware JavaScript). [Docs](https://developer.chrome.com/docs/lighthouse/performance/mainthread-work-breakdown?hl=nl)

### Passed audits
* Oorzaken van indelingsverschuivingen
* Vertraging van documentverzoek
* DOM-grootte optimaliseren
* Gedupliceerd JavaScript
* Gedwongen dynamische aanpassing
* INP-uitsplitsing
* Verouderde JavaScript-code
* Moderne HTTP
* Kijkvenster optimaliseren voor mobiel
* Verklein JavaScript
* Vermijdt enorme netwerkpayloads
* Markeringen en metingen voor gebruikerstiming
* JavaScript-uitvoeringstijd
* Afbeeldingselementen hebben expliciete width en height
* Pagina heeft herstel van Back-Forward Cache niet voorkomen

## Desktop
<img width="872" height="612" alt="image" src="https://github.com/user-attachments/assets/bab2f5dc-73fb-445c-a8e6-773cd1adade7" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/921a1e5c-6152-43ca-801c-2a9addc8bf33" />

### Diagnostische gegevens verschillen mobiel en desktop
Veel kwam overeen, het enige waar echt in verschil in zit is:
- Lange taken in de primaire thread vermijden
> Mobiel: 6 lange taken gevonden
<img width="500" alt="image" src="https://github.com/user-attachments/assets/4b5750f9-f09b-44e3-9ab7-23da8ae924ee" />

> Desktop: 2 lange taken gevonden
<img width="500" alt="image" src="https://github.com/user-attachments/assets/e271c78f-8611-419a-8016-b895febd2a77" />


***


# PageSpeed Insights
## Mobiel
<img width="500" alt="image" src="https://github.com/user-attachments/assets/d6069e30-bba8-4295-8a80-452adcb4e036" />

### Verschillen Lighthouse test en PageSpeed Insights
Bij de Lighthouse test kreeg ik een score van 96 en bij PageSpeed een score van 62.
De statistieken zijn allemaal in het rood
- Beperk niet-gebruikt JavaScript is in het rood
- Verklein de css is in het rood
- Niet-samengestelde animaties vermijden is van 23 naar 4 gegaan
- Lange taken in de primaire thread vermijden staat wel bij Lighthouse en niet bij PageSpeed Insights

## Desktop
<img width="500" alt="image" src="https://github.com/user-attachments/assets/8f83701f-bbd9-4d9b-bddf-f4269600d3d9" />

### Verschillen Lighthouse test en PageSpeed Insights
Bij de Lighthouse test kreeg ik een score van 99 en bij PageSpeed een score van 92.
- Largest Contentful Paint is 1,1s langer en dus oranje bij PageSpeed
- Beperk niet-gebruikt JavaScript is minder (omdat een extensie van mij niet mee wordt gerekend)
- Verklein de css was rood bij Lighthouse en is oranje bij PageSpeed
- Niet-samengestelde animaties vermijden is van 23 naar 4 gegaan

***

# WebPageTest
## Waterfall
<img width="1100" alt="export_04162026190446" src="https://github.com/user-attachments/assets/ca023f1b-30ba-4904-a76c-5ba954f3c87d" />

### Bevindingen
- Google Fonts ophalen gaat weer via DNS
<img height="30" alt="image" src="https://github.com/user-attachments/assets/3c329498-ea77-482a-9db9-2a6ff00ced6d" />

- Google Maps ophalen gaat weer via DNS
<img height="30" alt="image" src="https://github.com/user-attachments/assets/24babbb7-effa-471f-b39a-9c2e838f03ab" />

- Er wordt best wat CSS en JS geladen, voornamelijk uit het Thema en Plug-ins
<img height="300" alt="image" src="https://github.com/user-attachments/assets/68d0baf7-b2d2-421b-a0e6-2cf26eb9ec41" />

- Paar afbeeldingen en een SVG doen er ca. 1400 - 2000 ms over om te laden
<img height="150" alt="image" src="https://github.com/user-attachments/assets/9d84b44f-1f33-4fe1-ab38-1a76431978ac" />


