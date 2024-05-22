in deze les heb ik het over character access. hiermee kan je bijvoorbeeld met return of console log een bepaalde letter van een een string ophalen.

hier is een voorbeeld (comment tags staat mijn uitleg):

```javascript
const language = "JavaScript";

language[0]; //first character
language[1]; //second character
language[2]; //third character

// bij deze console log pakt hij de 2de letter van de string Javascript om dat de eerste letter met het getal 0 start
console.log(language[1]);
```

Ook kan je dit combineren met de .length

```javascript
const language = "JavaScript";

//hier pakt hij de ena laatste karakter van de string javascript 'P'
language[ language.length - 2 ];
```

in plaats van `language[]` kan je ook `language.at(getal)` doen. Met dit kan je ook negatieve getallen doen (start hij vanuit de andere kant van de string).