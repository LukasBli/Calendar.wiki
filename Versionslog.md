**Alpha-Version 0.2: Einbauen von EF Core, DI und dem MVVM Designpatter**

Der Code wurde auf das MVVM-Designpattern umgestellt, mit Dependency Injection und EF Core (SqlServer) erweitert, sowie die Logik entsprechend angepasst und optimiert.
Weitere Infos folgen in den nächsten Tagen...



***



**Alpha-Version 0.11: Optimierung des Wochenplaners**

Oberflächen:

* Hinzufügen einer Sonntags-Spalte im Wochenplaner

Funktionen:

* Wochenauswahl hinzugefügt: Ermöglicht das Wechseln zwischen verschiedenen Wochen. Die angezeigten Wochendaten und die Kalenderwoche werden entsprechend aktualisiert, jedoch werden die Terminblöcke derzeit noch nicht angepasst.

* Der „Speichern“-Button in der Termin-Oberfläche wird erst aktiv, wenn sowohl ein Titel als auch ein Typ für den Termin festgelegt sind.

* Das aktuelle Datum wird beim Erstellen eines Termins ermittelt und automatisch in das Datumfeld eingefügt.

* Der Terminblock wird basierend auf dem Wochentag des Datums korrekt auf dem Wochenplaner platziert.

* Die Checkbox „Ganzer Tag?“ in der Termin-Oberfläche funktioniert wie vorgesehen und berücksichtigt die ganztägige Einstellung.

* Die Zeitspanne in der Termin-Oberfläche kann nur innerhalb des angezeigten Zeitrahmens angepasst werden. Der Startzeitpunkt kann nicht nach dem Endzeitpunkt liegen.

Sonstiges:

* Code-Refactoring zur Verbesserung der Wartbarkeit und Struktur



***



**Alpha-Version 0.1: Der Einfache Wochen Planner**

Oberflächen:

* Hinzufügen der Wochen Planner-Oberfläche

* Hinzufügen der Termin-Oberfläche

* Implementierung des UserControl "Terminblock"

Funktionen:

* Möglichkeit zur Terminerstellung durch Rechtsklick auf 8:00 Uhr und Auswahl der Option "Termin erstellen"

* Der Terminblock ermöglicht die Anzeige und Bearbeitung der Termindetails durch einen Doppelklick mit der linken Maustaste auf den Terminblock. Änderungen sind im Wochen Planner nachverfolgbar.

* Das Terminfenster unterstützt funktionierende Eingabemöglichkeiten für Titel, Typ, Beschreibung, Zeitspannenangabe und Seitenhintergrund-Einstellung (Anmerkung: Die Zeitspannenangabe akzeptiert derzeit noch fehlerhafte Werte).

* Diese Logmeldung fasst die aktuellen Oberflächen und Funktionen der Alpha-Version 0.1 des Einfachen Kalenders zusammen, die Entwicklung und Verbesserungen sind im Gange.