# Linters

Door gebruik te maken van linters zorgen wij ervoor dat al onze code regels die we hebben afgesproken automatisch worden gecontroleerd tijdens het coderen met het commando `npm run dev:watch`.

Hieronder is te lezen welke linters wij hebben gebruikt en wat de regels zijn die wij opgesteld hebben.

## ESLint

[ESLint](https://eslint.org/) gebruiken wij in dit project om ervoor te zorgen dat onze code consistent blijft. Hiervoor hebben wij de volgende regels opgesteld:

1. 4 indents (tab)
2. enkele quotes
3. semicolon aan het einde van een regel code
4. maken gebruik van ES6

Deze zijn allemaal verwerkt in een config file:

<details>
  <summary>.eslintrc.json</summary>

```
{
    "env": {
        "browser": true,
        "es6": true
    },
    "extends": [
        "eslint:recommended"
    ],
    "globals": {
        "Atomics": "readonly",
        "SharedArrayBuffer": "readonly"
    },
    "parserOptions": {
        "ecmaVersion": 11,
        "sourceType": "script",
        "ecmaFeatures": {
            "globalReturn": true
        }
    },
    "rules": {
        "indent": [
            "error",
            4
        ],
        "linebreak-style": [
            "error",
            "unix"
        ],
        "quotes": [
            "error",
            "single"
        ],
        "semi": [
            "error",
            "always"
        ],
        "no-undef": "off"
    }
}
``` 
</details>

Naast de regels die vastgelegd zijn via ESLint, hebben wij ook nog een paar mondelinge afspraken waarvan het niet mogelijk was om dat te verwerken in ESLint. Dit zijn:

1. Voor callbacks gebruiken we een arrow function.
2. Bij gewone functies zetten we er `function` voor.

<details>
  <summary>Voorbeeld callback functie</summary>

```
app.get('/spotifylogin', (req, res) => {
    ...
});
```
</details>

<details>
  <summary>Voorbeeld gewone functie</summary>

```
function search (param) {
    console.log('joe');
}
```
</details>

## Stylelint

Om onze SCSS code consistent te houden hebben we ervoor gekozen om ook hiervoor gebruik te maken van een linter. De linter die wij hebben gekozen is: [Stylelint](https://github.com/stylelint/stylelint).  Wij hebben voor deze linter gekozen omdat hij overzichtelijker en makkelijker te configureren is voor SCSS dan bijv. [Prettier](https://prettier.io/) of ESLint.

Hiervoor hebben we voornamelijk de regels die in de [stylelint-config-sass-guidelines](https://github.com/bjankord/stylelint-config-sass-guidelines/wiki/Lint-Rule-Comparison) zijn opgesteld aangehouden. De belangrijkste regels hieruit zijn:

1. een SCSS bestand eindigt altijd met een nieuwe regel
2. properties staan in een block op alfabetische volgorde
3. bij het schrijven met decimale getallen die beginnen met een 0, kan deze weggelaten worden (dus `.5em` in plaats van `0.5em`)

Verder hebben wij zelf nog de regel toegevoegd dat er gewerkt moet worden met 4 indents (tab).

<details>
  <summary>.stylelintrc.json</summary>

```
{
    "extends": "stylelint-config-sass-guidelines",
    "rules": {
        "indentation": 4
    }
}
```
</details>