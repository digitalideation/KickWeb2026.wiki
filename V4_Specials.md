## Sticky und Fixed Elemente 

Ein Element mit dem Wert `fixed` auf dem Attribut `position` ist gänzlich aus dem Scroll Fluss der Seite ausgenommen. Es verdrängt die anderen Elemente nicht, sondern liegt fix an seinem Platz über dem übrigen Flow.<br/> 
`fixed` wird oft für Logos oder Navigation verwendet:
https://www.w3schools.com/howto/howto_css_fixed_menu.asp
<br/><br/>

Ein Element mit dem Wert `sticky` auf dem Attribut `position` scrollt normal im Fluss der Seite mit, bis es seine Position erreicht hat – das ist die, die man mit `top`, `left` oder `bottom`, `right` angegeben hat. Dann bleibt es dort stehen und scrollt nicht aus dem Viewport. <br/><br/>

`sticky` wird oft für Logos oder Navigation verwendet: Beispiel: https://www.w3schools.com/howto/howto_js_navbar_sticky.asp 
<br/><br/>

Der Unterschied von `sticky` zu `fixed` ist, dass `sticky` je nach Positionsangabe zuerst ein Stück normal mitscrollt. Es verändert also sein Verhalten, währenddem `fixed` immer auf seiner Position stehen bleibt. 

## Parallax 
Parallax-Scrolling ist ein Effekt im Webdesign, bei dem der Hintergrundinhalt (z. B. ein Bild) beim Scrollen mit einer anderen Geschwindigkeit als der Vordergrundinhalt bewegt wird. Dadurch entsteht eine Illusion von räumlicher Tiefe. <br/>
Es gibt verschiedene technische Möglichkeiten, einen Parallax Effekt zu erzeugen.<br/>

### 1. Parallax mit background-attachment 
Das Bild wird nicht über den `img` tag eingebunden, sondern über `background-image`. Durch den Wert `fixed` auf dem Attribut `background-attachment`scrollt der das Bild nicht mit dem Container mit. <br/> Es wird erst durch den nachfolgenden Inhalt verdeckt: <br/>

Erklärung: https://www.w3schools.com/howto/howto_css_parallax.asp <br/>
Demo: https://www.w3schools.com/howto/tryit.asp?filename=tryhow_css_parallax_percent 

### 2. Parallax mit JS Libraries 
Parallax Effekte, die über JavaScript gesteuert werden, geben mehr Kontrolle. So kann ein Element langsamer scrollen und ein anderes schneller – aber beide bewegen sich. <br/>

Eine elegante Lösung bietet die JavaScript Library GSAP mit dem beiden Plugins ScrollTrigger und ScrollSmoother: 
* https://gsap.com/docs/v3/Plugins/ScrollSmoother/ 
* https://gsap.com/docs/v3/Plugins/ScrollTrigger/
GSAP ist gut dokumentiert, aber die Lernkurve ist etwas steil. Ihr findet hier ein pfannenfertiges Beispiel. 

<br/>

<a href="https://github.com/digitalideation/KickWeb2026/blob/main/uebungen/tag4/gsasp-parallax.zip">LINK Beispiel</a>


### 3. Parallax mit CSS perspective

Die dritte Möglichkeit ist, mit CSS und der Property  `perspective` und dem `transform-style:preserve-3d;` eine 3D Simulation zu generieren. <br/>
Da tatsächlich eine 3D Perspektive gerendert wird, ist es schwieriger, die Grössen und Masse zu steuern. 
Je weiter etwas weg ist, desto kleiner wird es gerendert. <br/>
<a href="https://github.com/digitalideation/KickWeb2026/blob/main/uebungen/tag4/css-perspective-parallax.zip">LINK Beispiel </a>


