Hier leer ik wat string zijn (hoe je ze maakt en wat ze zijn en waarvoor je ze gebruikt)

## wat verteld de uitleg

**bij strings lees ik over wat er gebeurt als je iets achter een string zet**

* string.length laat de lengte van het woord zien. Als string "hoi" is is "hoi".length = 3

* .toLowerCase() en .toUpperCase() achter de string zet de text in de string over in kleine letters of hoofdletters. De reden waarom het () heeft is omdat het een action is die je uitvoerd en .lenght is een waarde die al berekend is.<br>

* console.log() is voor debugging dus het is niet hetzelfde als return.

## 1ste opdracht

ik moest ervoor zorgen dat ik de lenght terug krijg van alle strings die onderaan de code zaten in een console.log

mijn verwerking 

met return.str.length pak ik alles wat in het str event zit en word het weergeven met het aantal characters het heeft

```javascript
/**
 * @param {string} str
 */

function getCharCount(str) {
console.log(str.length)
return str.length;
}

// Sample usage - do not modify
console.log(getCharCount("Sam")); // 3
console.log(getCharCount("Alex 123")); // 8
console.log(getCharCount("Charley is here")); // 15

```

## 2de opdracht.

in de 2de opdracht doe ik eigelijk hetzelfde maar dan haal ik de strings op en zet het over in een upper case

mijn verwerking
```javascript
/**
 * @param {string} name
 */
function shoutMyName(name) {
return name.toUpperCase()
}

// Sample usage - do not modify
console.log(shoutMyName("Sam")); // "SAM"
console.log(shoutMyName("Charley")); // "CHARLEY"
console.log(shoutMyName("alex")); // "ALEX"

```

# 3de opdracht

Zelfde als de 2de opdracht maar dan omzetten in kleine letters

mijn verwerking

```javascript
/**
 * @param {string} name
 */
function lowerName(name) {
return name.toLowerCase()
}

// Sample usage - do not modify
console.log(lowerName("Sam")); // "sam"
console.log(lowerName("ALEX")); // "alex"
```