## Aanpak
Om mijn interacties te gaan bouwen heb ik de aanpak uit de instructies aangehouden:

**In HTML & CSS**
1. Voeg tijdelijk een nieuwe class die de interactie goed beschrijft (bijvoorbeeld _bibberen_) toe aan een HTML element;
2. Schrijf in CSS de regels om de interactie werkend te maken;
3. Haal de tijdelijke class weer weg uit de HTML.

**In Javascript**
1. Bedenk een naam die nog niet in gebruik is en declareer die met ```let```;
2. Selecteer met .js het juiste element uit de DOM met behulp van ```document.querySelector()```;
3. Gebruik in .js ```naam.addEventListener()``` om een event aan een element te koppelen;
4. Gebruik in .js ```naam.classList.toggle()``` om een andere class aan een element toe te voegen.

ProTip: Gebruik bij elke stap ```console.log()``` om te controleren of alles werkt zoals je verwacht dat het werkt.

## UI Events 1 t/m 10

### 1
**Beschrijving:** Als de gebruiker op de knop klikt, draait de knop 1 heel rondje.

![UI1](https://github.com/Annevd/fix-the-flow-ui-events/assets/144004647/959c8cec-a54a-4c0d-99f2-876739fc7765)

**Code uitleg:**
```JS
let frontend = document.querySelector('a:nth-of-type(1)') //hiermee selecteer ik de eerste link en voeg hem toe aan een variabele

frontend.addEventListener('click', rotate) //d.m.v addEventListener wordt er geluisterd naar een event, 
//in dit geval één muisklik en geef ik de opkomende functie een naam

function rotate() { //vervolgens zeg ik hier wat de functie die ik in de vorige regel heb benoemd moet doen
  frontend.classList.toggle('rotate') //dit toggled de class .rotate in de CSS
}
```
```CSS
.rotate {
  rotate: 360deg; /*zorgt ervoor dat de knop 1 rondje draait*/
  transition: 1s; /*duur is 1 seconde*/
}
```

[Interactie 1](https://annevd.github.io/fix-the-flow-ui-events/#frontend)

### 2
**Beschrijving:** Als de gebruiker op de knop klikt, veranderd de achtergrond kleur.

![UI2](https://github.com/Annevd/fix-the-flow-ui-events/assets/144004647/f3dcf5b8-597a-4137-9187-652fed77a1c6)

**Code uitleg:**
```JS
let design = document.querySelector('a:nth-of-type(2)') //hiermee selecteer ik de tweede link en voeg hem toe aan een variabele

design.addEventListener('click', background) //d.m.v addEventListener wordt er geluisterd naar een event, 
//in dit geval één muisklik en geef ik de opkomende functie een naam

function background() { //vervolgens zeg ik hier wat de functie die ik in de vorige regel heb benoemd moet doen
  design.classList.toggle('background') //dit toggled de class .background in de CSS
}
```
```CSS
.background {
  background-color:#ff00a8; /*geeft de knop een achtergrondkleur*/
  transition: 0.5s; /*duur is 0.5 seconde voordat de kleur verschijnt*/
  transition-timing-function: ease-in-out;
}
```

[Interactie 2](https://annevd.github.io/fix-the-flow-ui-events/#design)

### 3
**Beschrijving:** Als de gebruiker op de knop klikt, krijgt de achtergrond een regenboog animatie die steeds van kleur afwisselt.

![UI3](https://github.com/Annevd/fix-the-flow-ui-events/assets/144004647/5fd4641c-67a2-4d48-a629-dc07b5b0f873)

**Code uitleg:**
```JS
let and = document.querySelector('a:nth-of-type(3)') //hiermee selecteer ik de derde link en voeg hem toe aan een variabele

and.addEventListener('click', rainbow) //d.m.v addEventListener wordt er geluisterd naar een event,
//in dit geval één muisklik en geef ik de opkomende functie een naam

function rainbow() { //vervolgens zeg ik hier wat de functie die ik in de vorige regel heb benoemd moet doen
  and.classList.toggle('rainbow') //dit toggled de class .rainbow in de CSS
}
```
```CSS
.rainbow {
  animation: rainbow 4s linear infinite;
}

@keyframes rainbow { /*zorgt ervoor dat de achtergrond afwisselt tussen onderstaande 5 kleuren*/
  0% { background-color: hsl(0, 85%, 60%); }
  25% { background-color: hsl(81, 86%, 58%); }
  50% { background-color: hsl(194, 86%, 58%); }
  75% { background-color: hsl(276, 77%, 51%); }
  100% { background-color: hsl(323, 83%, 55%); }
}
```
[Interactie 3](https://annevd.github.io/fix-the-flow-ui-events/#and)

### 4
**Beschrijving:** Als de gebruiker op de knop dubbelklikt, gaat de knop shaken.

![UI4](https://github.com/Annevd/fix-the-flow-ui-events/assets/144004647/c4787e72-24fc-4ba7-ba48-f1488f86c23f)

**Code uitleg:**
```JS
let development = document.querySelector('a:nth-of-type(4)') //hiermee selecteer ik de vierde link en voeg hem toe aan een variabele

development.addEventListener('dblclick', shake) //d.m.v addEventListener wordt er geluisterd naar een event,
//in dit geval een dubbele muisklik en geef ik de opkomende functie een naam

function shake() { //vervolgens zeg ik hier wat de functie die ik in de vorige regel heb benoemd moet doen
  development.classList.toggle('shake') //dit toggled de class .shake in de CSS
}
```
```CSS
.shake {
  animation: shake .2s linear infinite;
}

@keyframes shake { /*zorgt ervoor dat de knop steeds draait en weer terugdraait waardoor het lijkt alsof het trilt*/
  0% { transform: rotate(0deg);}
  25% { transform: rotate(5deg);}
  50% { transform: rotate(0deg);}
  75% { transform: rotate(-5deg);}
  100% { transform: rotate(0deg);}
}
```
[Interactie 4](https://annevd.github.io/fix-the-flow-ui-events/#development)

### 5
**Beschrijving:** Als de gebruiker op 'a' klikt op een toetsenbord, draait de knop om zijn y-as.

![UI5](https://github.com/Annevd/fix-the-flow-ui-events/assets/144004647/5aaff928-2045-4f62-8fb1-7808b9c34125)

**Code uitleg:**
```JS
let sprint = document.querySelector('a:nth-of-type(5)') //hiermee selecteer ik de vijfde link en voeg hem toe aan een variabele

document.addEventListener('keydown', flip) // document.addEventListener omdat je het toetsenbord wil kunnen klikken in het gehele document, 
//niet alleen in een knop

function flip(e) { // e staat voor event, ook hier roep je de functie aan en zeg je eronder wat de functie moet doen
  if(e.key == "a") { // als de toets gelijk is aan 'a', doe dan dit:
    console.log("we hebben een "+e.key) // om te testen
    sprint.classList.toggle('flip') // dit toggled de .flip class in de CSS
  }
}
```
```CSS
.flip {
  transition: 1s; /*de duur is 1 seconde*/
  transform: perspective(15em) rotateY(360deg); /*flipt de knop om zijn y-as*/
}
```
[Interactie 5](https://annevd.github.io/fix-the-flow-ui-events/#sprint-5)

### 6
**Beschrijving:** Als de gebruiker over de knop hovert, verdwijnt de knop door middel van een blur.

![UI6](https://github.com/Annevd/fix-the-flow-ui-events/assets/144004647/0db3476d-6a45-432e-8e3f-4cf71bb9832b)

**Code uitleg:**
```JS
let fix = document.querySelector('a:nth-of-type(6)') //hiermee selecteer ik de zesde link en voeg hem toe aan een variabele

fix.addEventListener('mouseover', blur) //d.m.v addEventListener wordt er geluisterd naar een event,
//in dit geval een hover met de muis en geef ik de opkomende functie een naam

function blur() { //vervolgens zeg ik hier wat de functie die ik in de vorige regel heb benoemd moet doen
  fix.classList.toggle('blur') //dit toggled de class .blur in de CSS
}
```
```CSS
.blur {
  transition: 5s ease-in-out; /*de duur is 5 secondes*/
  filter:blur(100px); /*zorgt ervoor dat de knop geblurd wordt*/
}
```
[Interactie 6](https://annevd.github.io/fix-the-flow-ui-events/#fix)

### 7
**Beschrijving:** Als de gebruiker over de knop hovert, wordt de knop groter.

![UI7](https://github.com/Annevd/fix-the-flow-ui-events/assets/144004647/8717ec24-1b5b-486a-b1c6-7fac49ffef70)

**Code uitleg:**
```JS
let the = document.querySelector('a:nth-of-type(7)') //hiermee selecteer ik de zevende link en voeg hem toe aan een variabele

the.addEventListener('mouseover', scale) //d.m.v addEventListener wordt er geluisterd naar een event,
//in dit geval een hover met de muis en geef ik de opkomende functie een naam

function scale() { //vervolgens zeg ik hier wat de functie die ik in de vorige regel heb benoemd moet doen
  the.classList.toggle('scale') //dit toggled de class .scale in de CSS
}
```
```CSS
.scale {
  transform: perspective(15em) translateZ(6em); /*zorgt ervoor dat de knop 6em naar voren gaat in de z-as (lijkt groter)*/
  transition: 1s; /*de duur is 1 seconde*/
}
```
[Interactie 7](https://annevd.github.io/fix-the-flow-ui-events/#the)

### 8
**Beschrijving:** Als de gebruiker op de knop dubbelklikt, krijgt de knop een flikkerende achtergrond.

![UI8](https://github.com/Annevd/fix-the-flow-ui-events/assets/144004647/40da525a-a2db-4611-8076-9482c039d289)

**Code uitleg:**
```JS
let flow = document.querySelector('a:nth-of-type(8)') //hiermee selecteer ik de achtste link en voeg hem toe aan een variabele

flow.addEventListener('dblclick', flicker) //d.m.v addEventListener wordt er geluisterd naar een event,
//in dit geval een dubbele muisklik en geef ik de opkomende functie een naam

function flicker() { //vervolgens zeg ik hier wat de functie die ik in de vorige regel heb benoemd moet doen
  flow.classList.toggle('flicker') //dit toggled de class .flicker in de CSS
}
```
```CSS
.flicker {
  animation: flicker 0.1s steps(1,end) infinite; /*zorgt ervoor dat hij oneindig blijft flikkeren*/
}

@keyframes flicker { /*bevat de verschillende kleuren dit flikkeren*/
  25% {background: blue;}

  50% {background: purple;
       color: white;}

  75% {background: red;
       color: white;}

  100% {background: white;}
}
```
[Interactie 8](https://annevd.github.io/fix-the-flow-ui-events/#flow)

### 9
**Beschrijving:** Als de gebruiker op 'n' klikt op een toetsenbord, krijgt de knop een animatie met een negatieve achtergrond.

![UI9](https://github.com/Annevd/fix-the-flow-ui-events/assets/144004647/a5bc6ec5-54d3-4cd2-9878-8d1f22f5a7c0)

**Code uitleg:**
```JS
let user = document.querySelector('a:nth-of-type(9)') //hiermee selecteer ik de negende link en voeg hem toe aan een variabele

document.addEventListener('keydown', negative) //document.addEventListener omdat je het toetsenbord wil kunnen klikken in het gehele document,
//niet alleen in een knop

function negative(e) { // e staat voor event, ook hier roep je de functie aan en zeg je eronder wat de functie moet doen
  if(e.key == "n") { // als de key gelijk is aan 'n', doe dan dit:
    console.log("we hebben een "+e.key) // om te testen
    user.classList.toggle('negative') // dit toggled de .negative class
  }
}
```
```CSS
.negative {
  transition: 1s; /*de duur is 1 seconde*/
  animation: negative 2s linear infinite;
}

@keyframes negative { /*wisselt af tussen negatief filter en geen filter*/
  0% {filter:invert(1);}
  25% {filter:invert(0);}
  50% {filter:invert(1);}
  75% {filter:invert(0);}
  100% {filter:invert(1);}
}
```
[Interactie 9](https://annevd.github.io/fix-the-flow-ui-events/#user)

### 10
**Beschrijving:** Als de gebruiker over de knop hovert, draait de knop eerst een rondje en wordt daarna groter.

![UI10](https://github.com/Annevd/fix-the-flow-ui-events/assets/144004647/146cba6c-25e8-4404-8f7f-64977d1cb2ae)

**Code uitleg:**
```JS
let interface = document.querySelector('a:nth-of-type(10)') //hiermee selecteer ik de tiende link en voeg hem toe aan een variabele

interface.addEventListener('mouseover', turn) //d.m.v addEventListener wordt er geluisterd naar een event,
//in dit geval een hover met de muis en geef ik de opkomende functie een naam

function turn() { //vervolgens zeg ik hier wat de functie die ik in de vorige regel heb benoemd moet doen
  interface.classList.toggle('turn') //dit toggled de class .turn in de CSS
}
```
```CSS
.turn {
  transition: 1s cubic-bezier(0.125, 0.500, 0.505, 1.250);
  scale: 2; /*vergroot eerst de knop keer twee*/
  rotate: 1turn; /*draait de knop daarna 360deg*/
}
```
[Interactie 10](https://annevd.github.io/fix-the-flow-ui-events/#interface)


## DoD
- [x] Je hebt minstens tien interactie experimenten in code geïmplementeerd;
- [x]  Bij elke schets staat een korte beschrijving van de interactie;
- [x] Bij elke schets staat een korte uitleg hoe je code werkt;
