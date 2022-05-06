## Überführen der Daten aus der MongoDB in die PostgresDB 
* Warum? - Performantere Datenbank, welche uns erlaubt die große Menge an Datensätzen schneller zu durchsuchen
* Wie? 
  * ER-Diagramm erstellen, um herauszufinden, welche Felder im neuen Model verfügbar sein sollen - (Nicht alle gecrawlten Informationen sind für uns verwertbar)
  * Translator erstellen, welcher die benötigten Felder ausliest und als neues Model in die PostgresDB überführt
  * Translator Script ins docker-compose übernehmen


## Bereinigung der Daten 
* Einige Felder enthalten HTML Tags, welche entfernt werden müssen
* In den Tags werden unterschiedliche Schreibweisen verwendet (COVID-19, Coronavirus, Corona, usw.)