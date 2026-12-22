# Kurvenkratzer

2D-Rennspiel im Browser, gebaut fürs Handy.

**Spielen:** https://mogli-dot.github.io/kurvenkratzer/

## Live mit Freunden

1. Auf **Live** tippen, dann **Raum öffnen**.
2. Oben auf **Einladen** tippen und den Link schicken, zum Beispiel per WhatsApp.
3. Wer den Link öffnet, ist sofort im Raum. Ohne Anmeldung, ohne Konto.

Bis zu sechs Fahrer pro Rennen, dazu zehn Computergegner. Eigene Strecken lassen sich im Raum auswählen oder vorschlagen.

Die Handys verbinden sich direkt miteinander. Zum Finden nutzen sie den kostenlosen Vermittlungsdienst von [PeerJS](https://peerjs.com). Finden die Handys im Mobilfunk nicht direkt zueinander, leiten kostenlose Relay-Server die Daten weiter (PeerJS und Open Relay von Metered). Wichtig: Wer den Raum öffnet, muss das Spiel offen haben, während die anderen beitreten.

## Technik

Alles steckt in `index.html`: Spiel, Schrift (Barlow Condensed, SIL Open Font License 1.1) und PeerJS 1.5.5 (MIT-Lizenz).

## Eigener Weiterleitungsserver

Im Mobilfunk finden Handys oft nicht direkt zueinander. Dann braucht es einen Weiterleitungsserver (TURN).
Trag dafür in `turn.json` Benutzername und Passwort von einem kostenlosen ExpressTURN-Konto ein (Dashboard, Bereich „TURN Servers“).
Ob alles klappt, zeigt im Spiel unter **Live** der Knopf **Verbindung testen**.
