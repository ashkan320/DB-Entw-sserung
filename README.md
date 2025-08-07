
# DB Drainage

Einfacher Bemessungsrechner für Bahnsteigentwässerung (Android, Kotlin + Jetpack Compose).

## Eingaben
- Regenintensität (5a/15min): **L/(s·ha)** oder **mm/h** (KOSTRA-Wert bitte projektbezogen eintragen).
- Fläche A [m²], Abflussbeiwert C (z.B. Pflaster/Beton 0.85–0.95).
- Optional: Kapazität des Bestandsschachtes [L/s].
- Optional: kf-Wert des Bodens [m/s] für Versickerung.

## Ausgabe
- Bemessungsabfluss Q (Rationalmethode).
- Sammelleitung: DN, Gefälle, Kapazität, Fließgeschwindigkeit (Manning/Strickler).
- Heuristik Schächte (Anzahl, DN1000 standard).
- Drossel-/Retentionsbedarf und Puffervolumen (vereinfachter Ansatz 24h Absenkung).
- Rigolenbemessung (einfach, rechteckig, Speicherfaktor 0.35).

## Lokaler Build (APK)
1. Projekt in Android Studio öffnen.
2. **Build > Build APK(s)**.
3. `app-debug.apk` unter `app/build/outputs/apk/debug/` installieren.

## Hinweis/Haftung
Vereinfachte Verfahren. Prüfen gegen DWA-A 118/138, örtliche Satzungen/Normen und DB-Richtlinien.
