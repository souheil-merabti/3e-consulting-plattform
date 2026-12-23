# 3E Consulting – Plattform zur Personalvermittlung Algerien–Deutschland

3E Consulting verbindet Bewerber aus Algerien mit Arbeitgebern in
Deutschland und begleitet den ganzen Weg: Vorbereitung und Unterlagen,
Vermittlung, Ankunft und Integration.

Dieses Repository zeigt die **UML-Modellierung** der Webanwendung,
an der ich als Softwareentwickler bei 3E Consulting arbeite.

## Die Anwendung

- Bewerber aus Algerien registrieren sich mit Profil und Unterlagen
- Arbeitgeber in Deutschland stellen Stellen und Anforderungen ein
- Die Plattform bringt Bewerber und Stellen zusammen (Matching)
- Der Prozess wird in Schritten begleitet: Unterlagen prüfen,
  Bewerbung senden, Vorstellungsgespräch, Vertrag, Visum, Ankunft

## UML-Modellierung

Die Diagramme liegen im Ordner [`diagramme/`](diagramme/):

| Diagramm | Datei | Zeigt |
|----------|-------|-------|
| Use-Case-Diagramm | `diagramme/01_usecase.png` | Akteure (Bewerber, Arbeitgeber, Admin) und ihre Anwendungsfälle |
| Aktivitätsdiagramm | `diagramme/02_activity.png` | Ablauf von der Registrierung bis zur Vermittlung |
| Klassendiagramm | `diagramme/03_class.png` | Klassen, Attribute und Beziehungen des Systems |

Zusätzlich wurden ein ERD (Datenbankmodell) und Sequenzdiagramme
für die wichtigsten Abläufe erstellt (Teil der technischen
Dokumentation, hier nicht als Bild enthalten).

![Use-Case-Diagramm](diagramme/01_usecase.png)

![Aktivitätsdiagramm](diagramme/02_activity.png)

![Klassendiagramm](diagramme/03_class.png)

## Technik

- Webanwendung mit **PHP und MySQL**
- UML-Modellierung vor der Umsetzung: Anforderungen als Use Cases,
  Abläufe als Aktivitäts- und Sequenzdiagramme, Datenmodell als
  Klassen- und ER-Diagramm

## Was ich gelernt habe

- Anforderungen zuerst als Modell denken, bevor Code entsteht:
  Wer sind die Akteure, was sind ihre Ziele, wo sind die Grenzen
  des Systems?
- Aus Use Cases ein sauberes Klassen- und Datenbankmodell ableiten
- Diagramme so zeichnen, dass auch Nicht-Programmierer
  (Arbeitgeber, Bewerber) den Ablauf verstehen

## Autor

Souheil Merabti, Constantine (Algerien) – Softwareentwickler
bei 3E Consulting.
