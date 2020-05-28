# ESLint

[ESLint](https://eslint.org/) gebruiken wij in dit project om ervoor te zorgen dat we allemaal hetzelfde format qua code aanhouden. Hiervoor hebben wij de volgende rules opgesteld:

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

# Stylelint