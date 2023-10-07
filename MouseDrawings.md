# Mouse Drawings

<img src="images/brush-stroke.jpg" ><br/>


```js

function draw(){

    ellipse(mouseX, mouseY, 20,20);

    //spiegeln an der y-achse
    ellipse(width-mouseX, mouseY, 20,20);
}


```

## Position in ein Stilattribut übersetzen

```js
function setup() {
  createCanvas(510, 510);
  background(255);
}

function draw() {
    /*da die mouseX Position Werte von 0-510 enthalten kann, kann ich sie durch 2 teilen und erhalten Werte von 0-255 -> perfekt für den Farbkanal */
    fill(mouseX/2)
    ellipse(mouseX, mouseY, 10, 10);
}
```

## Ein Pixel Bild als Pinsel verwenden
* Beispiel: https://editor.p5js.org/hzuellig/sketches/gIeA8_qZy

## Eine Schrift als Pinsel verwenden
* Beispiel: https://editor.p5js.org/hzuellig/sketches/gr4KSLf2Y

## Einen Zustand exportieren 
Bilder über Taste `s` speichern:
```js
function keyReleased() {
    if (key == 's' || key == 'S') {
        let d = new Date();
        let now = d.getFullYear() + "" + (d.getMonth() + 1) + "" + d.getDate() + "" + (d.getHours() + 1) + "-" + (d.getMinutes() + 1) + "" + (d.getSeconds() + 1) + "-" + frameCount;
        saveCanvas(now, 'png');
    }
}
```

## Exchange Ideas
* https://miro.com/app/board/uXjVNdrYgOY=/?share_link_id=903318486541
* https://teddavis.org/p5live/

## Inputs Fortgeschrittene
```js
/* --was kann ein digitaler pinsel--*/
/* --auf welche informationen kann er zugreifen--*/
/*----------------------------------------------------*/
//zum Beispiel
/* -- position auf dem Koordinatensystem --*/
/* -- tempo, abstand aktuelle maus zur mauspos im frame vorher --*/
/* -- laufzeit des programms --*/
/* -- was ist bereits gezeichnet --*/

/* Position als Farbe: Rotkanal x-Achse, Blaukanal y-Achse */
fill(mouseX, mouseY, 0);

/* Breite, Hoehe */
console.log(width)
console.log(height)

/* Tempo */
let d = dist(mouseX, mouseY, pmouseX, pmouseY);

/* Laufzeit */
console.log(frameCount)

let d=(sin(frameCount)+1) * 10;
ellipse(mouseX, mouseY, d,d)


/* was ist bereits gezeichnet? 
Farbinformation an Mausposition 
Farben mischen?
*/

let strokeColor=color(255,20,40);

let c=get(mouseX, mouseY);
console.log(c);
let rot = red(c);
let gruen = green(c);
let blau = blue(c);

//mischen mit lerpColor usw., usf


```

Entwickle deine Idee eines digitalen, persönlichen Pinsels auf Basis der obigen Möglichkeiten. Oder nimm eines dieser Beispiele, dekonstruiere es und mach etwas Neues daraus.
* https://editor.p5js.org/hzuellig/sketches/SXkNkFktf
* https://editor.p5js.org/hzuellig/sketches/4mWhNwmal
* https://editor.p5js.org/hzuellig/sketches/1C4O8BtQp


<img src="images/Odin.png" width="400"><br/>