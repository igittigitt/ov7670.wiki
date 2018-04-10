# Gedanken zum Projekt

Wir wollen einfach mal mit dem Chip rumspielen und schauen wo uns das hinführt. Um auf einem möglichst niedrigen Einstiegslevel zu beginnen, haben wir uns für den OV7670 am Atmega328p (16 MHz) entschieden, wie man ihn auf zahlreichen Arduino-Boards (z.B. dem Nano, Uno) findet. Wohlwissend das wir damit weit unter den Möglichkeiten des Chips bleiben müssen.

Als Betriebs- und IO-Spannung haben wir damit 5V, wodurch für bestimmte Signale zum OV7670 eine Pegelanpassung auf 3,3V notwendig wird. Zur Vereinfachung haben wir dafür handelsübliche 4fach oder 8fach Pegelwandler verwendet. Das spielt für die Funktion keine Rolle, diese müssen auch nicht zwingend Bidirektional arbeiten können.

