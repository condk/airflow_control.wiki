## **# Funktion:**

Für einen Kellerraum soll eine Belüftungsanlage gebaut werden. Diese soll die Temperatur und Feuchtigkeit des Raumes überwachen und einen Rohr-Ventillator über eine Luftzufuhr und Luftabfuhr so ansteuern, dass die Temperatur und Feuchtigkeit in einem definierten Bereich gehalten wird. 

* Funktion 1: Frischluftzufur in den Kellerraum regeln

* Funktion 2: Umgebungsparameter überwachen und aufzeichnen (Temperatur, Luftfeuchtigkeit, (optional CO2 Gehalt))

## **# Betriebszustände:**
### Normalbetrieb:
grüne Status LED leuchtet

## Automatik Mode 
Auswahl durch Automatik Mode Taster und Anzeige durch zwei blaue LED

* Automatik Mode 1: Automatische Regelung Temperatur und Luftfeuchtigkeit (optional CO2)
  * Zielwerte: Temperatur und Luftfeuchtigkeit im Raum soll innerhalb folgender Grenzen liegen:
          Tmax = __ °C
          Tmin = __ °C
          LFmax = __ %
          LFmin = __ %
  * Belüftung wird aktiviert bei unter/überschreitung der Zielwerte
  * Belüftung soll nach max. 2h Dauerbetrieb für 4h ausgeschaltet bleiben

* Automatik Mode 2: Automatische Zeit-Steuerung
  * Belüftungszyklen pro Tag: 3x
  * Belüftungsdauer pro Zyklus: 15 min

## Manueller Mode 
Auswahl durch Manueller Mode Taster und Anzeige durch gelbe LED

* Manueller Mode 1: Temporäre manuelle Steuerung der Belüftung
  * Aktivierung der Lüftung durch Knopfdruck < 1s
  * Anzeige durch dauerhaftes leuchten der gelben LED
  * Belüftung bleibt für 30 min angeschaltet und schaltet sich danach automatisch wieder aus 
  * Mode wechselt zurück in den letzten Automatik Mode

* Manueller Mode 2: Dauerhafte manuelle Steuerung der Belüftung
  * Aktivierung der Lüftung durch Knopfdruck > 1s
  * Anzeige durch dauerhaftes blinken der gelben LED
  * Belüftung bleibt für 30 min angeschaltet und schaltet sich danach automatisch wieder aus
  * Mode wechselt NICHT zurück in Automatik Mode und bleibt in Manuellem Mode 2

### Fehlerzustand:
Status LED ist aus und rote Fehler LED blinkt