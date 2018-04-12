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
