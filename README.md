# Energiewende Baukasten

Ein interaktiver Energiemix-Planer für die deutsche Energiewende — als einzelne HTML-Datei, keine Dependencies, kein Build-Schritt.

## Was ist das?

Du wählst bis zu 6 Energietechnologien und kombinierst sie zu deinem persönlichen Energiemix. Das Tool bewertet den Mix anhand des **Energie-Trilemmas**:

- **Nachhaltigkeit** (40 %) — CO₂-Emissionen, erneuerbare Quellen
- **Stabilität** (35 %) — Versorgungssicherheit, steuerbare vs. variable Erzeugung, Speicherabsicherung
- **Wirtschaftlichkeit** (25 %) — Stromgestehungskosten (LCOE)

Diversität und Speicherabsicherung im Mix bringen Bonuspunkte. Warnungen weisen auf typische Schwachstellen hin (z. B. Dunkelflauten-Risiko bei rein variablen Erzeugern ohne Speicher).

## Technologien

| Kategorie | Karten |
|---|---|
| Stromerzeugung | PV Dachanlage, PV Freifläche, Wind Onshore, Wind Offshore, Biomasse, Wasserkraft, Gaskraftwerk (GuD), Tiefengeothermie |
| Speicher | Batteriespeicher, Pumpspeicherkraftwerk |
| Wärme & Effizienz | Wärmepumpe, Fernwärme / KWK, Serielles Sanieren |
| Suffizienz | Suffizienz |

## Datenquellen

Alle Kennzahlen basieren auf wissenschaftlichen Quellen:

- **LCOE**: Fraunhofer ISE, *Stromgestehungskosten erneuerbarer Energien* (Juli 2024)
- **CO₂ Lifecycle**: IPCC AR5 WGIII Annex III (Medianwerte in gCO₂eq/kWh)
- **Leistung & Verfügbarkeit**: Spickzettel Energiewende

## Nutzung

Einfach `index.html` im Browser öffnen — fertig. Kein Server, keine Installation.

Das Design passt sich automatisch dem Hell-/Dunkel-Modus des Geräts an (`prefers-color-scheme`).

## Technischer Aufbau

Eine einzige selbst enthaltene HTML-Datei mit inline CSS und JavaScript. Externe Abhängigkeiten beschränken sich auf Google Fonts (Space Grotesk, DM Sans, DM Mono) — die App funktioniert auch ohne Internetverbindung, dann mit Systemschriften.
