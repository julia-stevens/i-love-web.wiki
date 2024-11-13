# Sprint 4 Look and Feel 
## Week 1
## Woensdag 13 november 2024

### Wat heb je vandaag gedaan? / Wat heb je geleerd? 
#### Custom Properties & Stylesheet
Tijdens de les zijn we aan de slag gegaan met custom properties en hebben we deze toegepast in onze eigen stylesheet. 

Zie hier het resultaat: https://vsheo.github.io/look-and-feel-styleguide/

Ik heb o.a. de `class`es in HTML aangepast, door een `class` toe te voegen: 

```html
<code class="brand-primary brand-primary-veronica">#0091FF</code>
```

In CSS definieer je dan één keer `brand-primary` en per radiozender geef je andere waarde (kleur) mee aan de custom property die in `brand-primary` de achtergrond kleur bepaald: 

```css
/* dit wordt dus per radiozender herhaald */
.brand-primary-veronica { 
    --brand-primary: #0091FF;
}

/* deze regel hoef ik dan maar één keer te definiëren */
.brand-secondary {
    background-color: var(--brand-secondary);
}
```

Daarnaast heb ik het font toegevoegd door het bestand met de juiste `font-face` toe te voegen en dit in CSS aan te roepen met `@font-face`
```css
/* Extra Light */
@font-face {
    font-family: 'Brutal Type';
    src: url('./font/BrutalType-ExtraLight.ttf') format('truetype');
    font-weight: 200;
    font-style: normal;
}
```

Eerst hadden we veel custom properties in de `:root` staan, maar vandaag hebben we geleerd dat het beter is om deze dieper in de DOM te stoppen, dit hebben we dus aangepast, door o.a. classes toe te voegen voor de kleuren: https://github.com/vsheo/look-and-feel-styleguide/blob/241f13059d4414676040bf38ee261966de9d70a5/mediahuis.css#L21-L161.

Daarnaast hebben we de `:root` vervangen voor `body` voor een aantal globale eenheden, zoals: `font-size`: https://github.com/vsheo/look-and-feel-styleguide/blob/241f13059d4414676040bf38ee261966de9d70a5/mediahuis.css#L9-L12. 

Ook heb ik geleerd dat specificity erg belangrijk is, met name bij het gebruiken en samenwerken van verschillende css bestanden. Hiervoor heb ik verschillende experimenten uitgevoerd: 

### Hoe ga je de nieuwe CSS in code verwerken? 
Deze stylesheet ga ik koppelen aan mijn eigen werk. [nog aan vullen o.b.v. experimenten]

### Waar ga je afspraken noteren? 
Onze afspraken heb ik genoteerd in de [ReadMe](https://github.com/vsheo/look-and-feel-styleguide/blob/main/README.md)

Vandaag hebben we een nieuwe afspraak gemaakt, namelijk over de benaming van (nieuwe) custom properties. Dit doen we volgens deze regel: 
[element naam]-[element naam specificatie]-[beschrijving functie custom property]