# Was für Probleme sind aufgetreten und wie können wir diese ausdribbeln?
<p align="center">
  <img width="460" height="300" src="https://user-images.githubusercontent.com/45241892/165919379-fe37af9c-6e20-43cf-8516-341d75a39cf8.gif">
</p>

## NEWS-API
### Request-Limit
* Das Request Limit beträgt 100 Requests pro Tag
* **Idee:** Automatisiert neuen API_KEY generieren

### Pagesize
* Maximal 100 Einträge pro Request
* **Lösung:** Setzen von Zeitintervallen, um die Pagesize zu reduzieren. Dies wird in 15 Minuten Intervalle aufgeteilt


### Archivdaten
* Wir können Daten maximal einen Tag aus der Vergangenheit abrufen
* **Lösung:** Wir starten frühzeitig mit dem Crawling, um schnell eine große Datenbasis aufzubauen