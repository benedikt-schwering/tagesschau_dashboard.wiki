# TagesschauAPI
Die TagesschauAPI stellt die Artikel der Tagesschau zur Verfügung. Dabei können alle aktuellen Artikel, sowie eine Liste an Artikeln, wie sie auch auf der Startseite der Tagesschau zu sehen ist, zurückgegeben.
Zu den Artikel gibt es viele Metadaten, z.B. werden den Artikel verschiedene Tags zugeordnet. Zudem werden über die API auch Aktualisierungen der Artikel freigegeben.

Die Daten der TagesschauAPI werden als JSON zurückgeliefert, eine Verarbeitung gestaltet sich also relativ leicht.
## Beispielaufruf
https://www.tagesschau.de/api2/homepage/

# NewsAPI
Die NewsAPI kann nicht nur Artikel der Tagesschau, sondern auch Artikel vieler verschiedener Sender, auch aus verschiedenen Ländern zur Verfügung stellen. Zur Verwendung ist ein API-Key erforderlich, für welchen man sich mit einer E-Mail Adresse registrieren muss.
Die Artikel der NewsAPI sind zwar vielfältiger was die Sender angeht, allerdings mangelt es hier an Metadaten, die Artikel haben z.B. keine Tags zugeordnet und es werden auch keine Aktualisierungen der Artikel verarbeitet.

Auch bei der NewsAPI werden die Daten im JSON-Format zurückgeliefert.
## Beispielaufruf
https://newsapi.org/v2/everything?q=bitcoin&apiKey=3779c54097fe41419dec158e4f630c4a