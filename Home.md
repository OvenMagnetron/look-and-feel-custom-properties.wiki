## Analyseren
Ik heb eerst gekeken welke elementen ik kan maken door custom properties.
Deze heb ik opgeschreven:
- Fonts (Roman, Medium, Black)
- Kleuren (Primary, Secondary, Button etc.)
- Font-sizes (Headings, large, medium, small etc.)
- Borders (Radius, grootte etc.)
- Buttons (Search buttons etc.)
- Spacing (Margins, padding etc.)
- Extra benodigdheden (Hidden, disabled etc.)

## Bouwen
Ik heb gekeken naar [onze styleguide](https://annelinderaadsheer.github.io/look-and-feel-living-styleguide/) hieruit heb ik gekeken of ik dingen kon verbeteren.  
Ik zag dat sommige code herhaal wordt, dat is niet de bedoeling.   
Ik heb dit opnieuw gebouwd waardoor code niet herhaal wordt.  
```CSS
body {
    /* Colors */
    --body-color: #E4E9F7;
    --primary-color: #FF0000;
    --secondary-color: #fff;
    --tertiary-color: #000;
    --quaternary--color: #efefef;
    --primary-color-light: #F6F5FF;
    --primary-color-dark: #d4d4d4;
    --toggle-color: #DDD;
    --text-color: #707070;
    --hover-color: #454545;

    /* Font-sizes */
    --icon-text: 28px;
    --large-text: 20px;
    --medium-text: 18px;
    --small-text: 16px;

    /* Font-weight */
    --primary-weight: 500;
    --secondary-weight: 800;

    /* Spacings/heights */
    --button-height: 45px;

    --primary-space: 1em;
    --secondary-space: 2em;

    /* Borders */
    --button-radius: 5px;

    /* Extra */
    --primary-transition: 0.3s;

    background-color: var(--body-color);
    font-family: AvenirMedium;
    margin: var(--secondary-space);

}

::selection {
    background-color: var(--primary-color);
    color: #fff;
}

/* HTML - Buttons */
button {
    width: auto;
    height: var(--button-height);
    border: none;
    color: var(--secondary-color);
    background-color: var(--tertiary-color);
    border-radius: var(--button-radius);
    font-size: var(--medium-text);
    font-weight: var(--primary-weight);
    transition: var(--primary-transition);
    cursor: pointer;
    margin-bottom: var(--primary-space);
    padding-inline: var(--primary-space);
}
```
Hierdoor krijg je een nette site met nette code, je kunt nu alle elementen herbruiken zonder problemen.
De website lijkt op elkaar, heeft dezelfde paddings, borders etc.

[Bekijk hier mijn verbeterde versie van de styleguide.](https://ovenmagnetron.github.io/look-and-feel-custom-properties/)
