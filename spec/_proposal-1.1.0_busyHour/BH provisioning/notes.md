# BH Berechnung als Teil vom p1StreamPmData

- mostRecentPeriodEndTimes (ts1) von vorher bereitgestellten resultCCs werden für alle Interfaces abgefragt, um alte Daten rauszufiltern
- mostRecentPeriodEndTimes (ts2) werden für das aktuelle rawCC/resultCC (?) berechnet
  -> beides pro Interface im Device

- für jedes Interface prüfen:
  - wenn ts1 = von gestern
  - und ts2 = von heute
  -> Daten vom Vortag sind für das Interface potentiell vollständig abgerufen
- das muss entweder für jedes Interface aus dem rawCC gelten,
  oder für Interface, für die das nicht gilt, muss der Tag aus ts1 schon heute statt gestern sein

- der Sprung von gestern nach heute muss mindestens für 1 Interface beim aktuellen rawCC/resultCC (?) passiert sein
  -> wenn das nicht der Fall ist, aber die ts1 alle schon auf heute stehen, dann sollten die BH-KPIs bereits in einer vorherigen Iteration berechnet worden sein


=> sobald für alle Interfaces die letzten 24h da sind, dann kann die BH berechnet werden
   - dazu müssen die alten ResultCCs aus dem dataStore gelesen werden


Spezialfall: neue Interfaces:
- wenn das ganze Gerät neu ist, gibt es gar keine ts1
- wenn nur das Interface neu ist, dann gibt es nur kein ts1 für dieses Interface

-> bei Mycom: es wird einfach auf den vorhandenen Daten berechnet. Wenn da z.B. ein Teil der Daten gefehlt hat, wird der Wert ggf. falsch berechnet
-> Entscheidung: hier auch so machen oder Spezialfallbehandlung?
---> einfacher wäre keine Spezialfallbehandlung zu machen


---
- mostRecentPeriodEndTimes aus vorherigem Durchlauf: werden bei p1LoadRawCc aus dem DataStore gelesen
  -> wird nicht an p1ProcessDevice zurückgeliefert
- mostRecentPeriodEndTimes aus aktuellen Durchlauf: werden in p1CreateResultCc bestimmt und es wird ein neuer interfaceMetadata block erzeugt
  -> dieser wird nicht in p1CreateResultCc geschrieben, sondern an p1ProcessDevice zurückgegeben und dort in den DataStore geschrieben (überschreibt existierenden Datensatz)

==> d.h. wenn man obige Bestimmung vornimmt, ob was zu tun ist, braucht man noch den alten Datensatz
-> p1ProcessDevice sollte 2 interfaceMetadataLists haben -> die alte und die neue. Die kann man dann vergleichen und basierend darauf die Aggregation machen
-> Vorschlag: nach dem Schreiben in den DataStore machen, dann liest man einfach alle Batches aus dem DataStore aus; wenn man das vorher macht, muss man die
   auch auslesen und alle verarbeiten aber das aktuelle resultCC, das noch nicht geschrieben wurde, muss noch zusätzlich behandelt werden

=> aber: wenn die BH Werte dann auch in den DataStore geschrieben werden sollen, bräuchte man noch eine zweite p1Storing function (oder man macht p1Storing so, dass der Input
optional der bisherige ist, oder die neuen BH Daten)


---
Welches Timestamp um Zugehörigkeit zur Stunde zu berechnen?
- aktuell gibt es nur periodEndTime
- künftig könnte es noch eine normalisierte periodEndTime geben (y:00, y:15, y:30, y:45)
  - Je nach Mapping-Regeln KÖNNTE dabei eine periodEndTime von y:00 nach  x:45 bzw. von y:45 nach z:00 gemappt werden
  - d.h. die Zugehörigkeit des Datensatzes zur jeweiligen Stunde ändert sich
  - dieses Timestamp gibt es noch nicht
- man könnte die Function so anlegen, dass die entweder mit dem original Timestamp arbeitet oder mit dem normalisierten
  (Umschaltbar über profileInstance) 