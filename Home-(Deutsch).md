# BPM & Offset Analyzer — Benutzerhandbuch

Willkommen zur offiziellen Dokumentation von **BPM & Offset Analyzer**, einem modularen Audioanalyse-Tool, das speziell zur Optimierung des Workflows von osu!-Mappern entwickelt wurde.

---

## Inhaltsverzeichnis

1. **[Einführung und Funktionen](#einführung-und-funktionen)**
2. **[Installations- und Erste Schritte-Anleitung](#installations--und-erste-schritte-anleitung)**
3. **[Wie die Analyse funktioniert](#wie-die-analyse-funktioniert)**
4. **[Schritt-für-Schritt-Handbuch](#schritt-für-schritt-handbuch)**
5. **[Häufig gestellte Fragen und Support](#häufig-gestellte-fragen-und-support)**

---

## 1. Einführung und Funktionen
Diese Anwendung automatisiert die Erkennung von BPM-Änderungen und Offsets direkt aus Audiodateien, sodass Mapper Zeit bei der rhythmischen Synchronisation sparen können.

* **Intuitive Benutzeroberfläche:** Entworfen in einem minimalistischen Dark Theme.
* **Lokale Verarbeitung:** Die gesamte Analyse wird lokal auf Ihrem PC mithilfe optimierter Python-Skripte durchgeführt.
* **Kompatibilität:** Nahtlos integrierbar in die Anforderungen des osu!-Mappings.

---

## 2. Installations- und Erste Schritte-Anleitung
1. Gehen Sie zum **Releases**-Bereich des Repositorys und laden Sie das `.zip`-Archiv der Alpha-Version herunter.
2. Entpacken Sie das Archiv an einem Ort Ihrer Wahl.
3. Öffnen Sie den entstehenden Ordner und suchen Sie nach der ausführbaren Datei (`main.exe`) im Ordner `main/`.
4. Lesen Sie die im Stammverzeichnis enthaltene `README.txt`, falls Sie Schnellanweisungen in verschiedenen Sprachen benötigen.

---

## 3. Wie die Analyse funktioniert
Die Engine der Anwendung untersucht Audio-Transienten und spektrale Dichte, um die Hauptschläge und Tempovariationen zu schätzen, und generiert eine detaillierte Liste von Offsets und Schlägen pro Minute (BPM).

---

## 4. Schritt-für-Schritt-Handbuch
1. **Starten Sie die Anwendung**, indem Sie die Hauptdatei ausführen.
2. **Laden Sie die Audiodatei** des Songs, den Sie analysieren möchten.
3. **Führen Sie die Analyse aus** und warten Sie, bis das System die Metriken verarbeitet hat.
4. **Überprüfen Sie die Ergebnisliste** auf dem Bildschirm mit den BPM-Änderungen und deren genauen Zeitstempeln.

---

## 5. Häufig gestellte Fragen und Support
* **Was soll ich tun, wenn die Analyse leicht vom Rhythmus abweicht?** *(Abschnitt zur manuellen Anpassung folgt in Kürze)*.
* **Wo kann man Fehler melden?** Sie können direkt im GitHub-Repository des Projekts ein *Issue* öffnen.