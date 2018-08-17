# Open Drain
Da mir als Neueinsteiger die Funktionsweise des "Open-Drains" nicht bekannt war und ich davon ausgehe, dass ich damit nicht alleine bin, möchte ich diesen Abschnitt dazu nutzen, Neulingen einen kurzen und hoffentlich verständlichen Überblick zu verschaffen.

### Open Drain - wofür?
tbc.

### physikalisches Grundprinzip
tbc.

### Umsetzung am AVR-Controller
<p>Die Umsetzung am AVR Mikrocontroller stellt sich als relativ leicht dar. Zunächst muss man sich als Neueinsteiger, aber von der Vorstellung trennen, dass ich den anliegenden Spannungspegel nur beeinflussen kann, wenn der Pin des Controllers auf Ausgang geschaltet ist.</p>
<p>Nach wie vor wollen wir zwei Pegelstufen am Ausgang erzielen: High und Low <br>
Um den High-Pegel zu erreichen, wird der Pin als Eingang geschaltet. Dadurch besteht eine hohe Impedanz am PIN und der externe (oder ggf. interne) Pull-Up Widerstand zieht die Leitung auf High (vorausgesetzt keiner der anderen Kommunikationspartnern auf dem Bus zieht die Leitung in diesem Moment auf Low). Somit erreiche ich einen High-Pegel auf der Busleitung, ohne den Leitungs-Pin explizit auf High zu schalten.</p>
<p>Zum erzielen eines Low-Signals schalte ich den Pin auf Ausgang und lege eine Low Signal an den Pin an. Dadurch fließt der Strom über den Pin des Controllers, der dadurch auf GND geschaltet wird, ab und es liegt ein Low-Pegel an der Leitung an.</p>

**Beispiel:**<br>
<p>Der Pin PC4 am Controller soll als SDA-Leitung des Busses dienen, die über einen externen Pull-Up Widerstand an VCC angeschlossen ist.</p>

Zum erzeugen einer logischen 1 wird das 4. Bit in PORTC und ebenfalls im DDRC  gelöscht.

`PORTC &= ~(1<<4);`<br>
`DDRC &= ~(1<<4);`

Zum erzeugen einer logischen 0 wird das 4. Bit in PORTC ebenfalls auf 0 belassen und über das DDRC der Pin auf Ausgang mit dem Pegel-Low geschaltet:

`PORTC &= ~(1<<4);`<br>
`DDRC |= (1<<4);`

# OV7670 - mit FIFO
In diesem Kapitel wird das OV7670 Kameramodul mit verbautem FIFO beschrieben.
Im Gegensatz zu Gegensatz zu der Variante ohne FIFO besitzt dieses Modul 22 nach außen geführte PINs.
![Pin-Layout](https://image.ibb.co/cva398/Post.png)

## Pin Beschreibung
<table>
<tr><th>Input/Output</th><th>Pin Bezeichnung</th><th>Beschreibung</th></tr>
<tr><td>Input</td><td>3.3V</td><td>Über diesen Pin wird die Kamera mit Strom versorgt</td></tr>
<tr><td>Input</td><td>GND</td><td>Dieser Pin wird mit dem GND des Mikrocontrollers verbunden</td></tr>
<tr><td>Input</td><td>SIOC</td><td>SCCB Clock - Interface zur I2C Clock des Atmegas kann genutzt werden</td></tr>
<tr><td>Input/Output</td><td>SIOD</td><td>SCCB Data - Interface zur I2C Daten Leitung des Atmegas kann genutzt werden</td></tr>
<tr><td>Output</td><td>VSYNC</td><td>Markiert den Anfang eines Bildes</td></tr>
<tr><td>Output</td><td>HREF</td><td>Während ein Datenbyte am Videoausgang anliegt, ist dieser Pin HIGH</td></tr>
<tr><td>Output</td><td>D7...D0</td><td>Video Output Byte</td></tr>
<tr><td>Input</td><td>RST</td><td>Mit diesem Pin wird die Kamera reseted</td></tr>
<tr><td>Input</td><td>PWDN</td><td>Mit diesem Pin kann die Kamera in den PowerDown Modus versetzt werden</td></tr>
<tr><td>Output</td><td>STR</td><td>Mit diesem Pin kann eine externe Beleuchtung angesteuert werden</td></tr>
<tr><td>Input</td><td>RCK</td><td>Clock mit der die Daten von dem Video Port eingelesen werden</td></tr>
<tr><td>Input</td><td>WR</td><td>Mit diesem Pin wird der Schreibzugriff auf den Frame Buffer Speicher gewährt</td></tr>
<tr><td>Input</td><td>OE</td><td>Steuerung des Camera Outputs, Feststellen ob die anliegenden Daten gültig sind</td></tr>
<tr><td>Input</td><td>WRST</td><td>Der Schreibzeiger des Buffers wird auf den Anfgang des Buffers gesetzt</td></tr>
<tr><td>Input</td><td>RRST</td><td>Lesezeiger des Buffers wird auf den Anfang des Buffers gesetzt</td></tr>
</table>

tbc.

# AL422B - 3M-Bit Frame Buffer
Der IC AL422B ist ist ein First-In-First-Out Buffer, der auf der OV7670 Variante mit FIFO verbaut ist.
Dieser Abschnitt soll ein Grundverständnis über die Funktionsweise dieses Bausteins und dessen benötigten Ein- bzw. Ausgänge in Zusammenhang mit der Nutzung des OV7670 vermitteln.

## Pin Beschreibung
tbc.

## Funktionen
tbc.

## Initialisierung

## Lesezugriff
Befinden sich /RE und /OE auf einem Low-Pegel und RCK weißt eine steigende Flanke auf, so wird der Datenoutput D0-D8 in die Datenregister geschrieben. Die Daten stehen nach 15ns zur Verfügung.
tbc.
