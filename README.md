# LabVIEW PID-Regler Simulator

Interaktiver PID-Regler mit simulierter Regelstrecke für Lern- und Testzwecke.

## Version
- LabVIEW 2017 (17.0)

## Funktionen

- PID-Regler Implementierung
- Simulierte PT1-Strecke
- Echtzeit-Visualisierung
- Parameter-Tuning
- Sollwert-Vorgabe

## Features

### PID-Regler
- **P-Anteil** (Proportional): Sofortige Reaktion auf Regelfehler
- **I-Anteil** (Integral): Eliminiert stationäre Regelfehler
- **D-Anteil** (Differential): Dämpft Schwingungen

### Einstellbare Parameter
- Kp (Proportionalbeiwert): 0.1 - 10
- Ki (Integralbeiwert): 0 - 5
- Kd (Differentialbeiwert): 0 - 2
- Abtastzeit: 10ms - 1000ms

### Regelstrecke
- PT1-Glied Simulation
- Einstellbare Zeitkonstante
- Einstellbare Verstärkung
- Totzeit optional

### Visualisierung
- Sollwert (rot)
- Istwert (blau)
- Stellgröße (grün)
- Regelfehler-Anzeige
- Kenngrößen (Überschwingen, Ausregelzeit)

## Verwendung

1. Projekt in LabVIEW 2017 öffnen
2. `PID_Regler.vi` ausführen
3. Streckenparameter einstellen
4. PID-Parameter konfigurieren
5. Sollwert vorgeben
6. "Start" drücken für Regelung

## Tuning-Methoden

### Ziegler-Nichols Methode
1. I- und D-Anteil auf 0 setzen
2. Kp erhöhen bis Dauerschwingung
3. Parameter nach Tabelle berechnen

### Einstellregeln
- **Nur P**: Schnell, aber stationärer Fehler
- **PI**: Kein Restfehler, kann schwingen
- **PID**: Optimal, aber komplex

## Anwendungsbeispiele

- Temperaturregelung
- Drehzahlregelung
- Füllstandsregelung
- Positionsregelung
- Druckregelung

## Regelgüte-Kriterien

- **Überschwingen**: < 10% (gut)
- **Ausregelzeit**: Möglichst kurz
- **Stationärer Fehler**: = 0
- **Stabilität**: Dauerschwingungen vermeiden

## Mathematik

PID-Algorithmus:

```
u(t) = Kp * e(t) + Ki * ∫e(t)dt + Kd * de(t)/dt
```

Wobei:
- u(t) = Stellgröße
- e(t) = Regelfehler (Sollwert - Istwert)
- Kp, Ki, Kd = PID-Parameter

PT1-Strecke:

```
G(s) = K / (T*s + 1)
```

Wobei:
- K = Verstärkung
- T = Zeitkonstante

## Systemanforderungen

- LabVIEW 2017 oder höher
- Windows 7/8/10
- Min. 4 GB RAM
- Control Design Toolkit (optional)

## Erweiterungen

- Verschiedene Streckentypen (PT2, PTn)
- Anti-Windup für I-Anteil
- Störgrößenaufschaltung
- Auto-Tuning
- Fuzzy-Regler Vergleich
- Hardware-Integration

## Didaktische Hinweise

Ideal für:
- Regelungstechnik-Studium
- Automatisierung-Training
- PID-Tuning Übungen
- Systemverhalten verstehen

## Troubleshooting

- **Schwingungen**: D-Anteil erhöhen, P-Anteil reduzieren
- **Zu langsam**: P-Anteil erhöhen
- **Restfehler**: I-Anteil erhöhen
- **Instabil**: Alle Parameter reduzieren
