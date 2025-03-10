Dieses Dokument zeigt, wie das SwaggerHub-Tool zur Erstellung von API-Dokumentationen verwendet wird.
# Wie man API-Dokumente in SwaggerHub schreibt
Um die effektive Nutzung der API zu gewährleisten, ist eine verständliche und datengestützte Dokumentation erforderlich. SwaggerHub bietet sofortige Einblicke auf Grundlage relevanter Daten und ermöglicht es, detaillierte und hilfreiche Dokumentationen in Echtzeit zu erstellen.
## Begriffe, die du kennen solltest
**API** (Application programming interface) ist eine Möglichkeit für zwei oder mehr Computerprogramme oder Komponenten, miteinander zu kommunizieren.

**API Dokumentation** ist eine Sammlung von Anweisungen, die beschreibt, wie eine bestimmte API und ihre Dienste verwendet werden. Sie enthält in der Regel Codebeispiele, Tutorials und Details zu Funktionen, Klassen und Rückgabetypen.
## Prozessablauf
Um die API-Einführungsseite in SwaggerHub hinzuzufügen, gehe wie folgt vor:
1. [Erstelle deine API](https://github.com/ozhup/Documentation_writing_samples/wiki/1.1-(GERMAN)-SwaggerHub:-Aufgabenorientierte-Softwaredokumentation#erstelle-deine-api)
1. [Öffne das Bearbeitungstool](https://github.com/ozhup/Documentation_writing_samples/wiki/1.1-(GERMAN)-SwaggerHub:-Aufgabenorientierte-Softwaredokumentation#%C3%B6ffne-das-bearbeitungstool)
1. [Bearbeite die API-Informationsseite](https://github.com/ozhup/Documentation_writing_samples/wiki/1.1-(GERMAN)-SwaggerHub:-Aufgabenorientierte-Softwaredokumentation#bearbeite-die-api-informationsseite)
1. [Exportiere die Dokumentation](https://github.com/ozhup/Documentation_writing_samples/wiki/1.1-(GERMAN)-SwaggerHub:-Aufgabenorientierte-Softwaredokumentation#exportiere-die-dokumentation)
### Erstelle deine API
Um eine API zu erstellen: 
1. Klicke im linken Seitenmenü auf **Create new**.
1. Wähle **Create new API**.
1. Fülle die Felder im sich öffnenden Dialogfenster aus. 
1. Klicke auf die Schaltfläche **Create API**. 
![image](https://github.com/ozhup/api_documentation_writing_sample/assets/140613069/ecbcd269-89a1-442f-a169-36add8eab13e)

Sobald du deine API erstellt hast, wird sie automatisch im Bearbeitungsmodus geöffnet. Außerdem kannst du deine neu erstellte API im Bereich **My Hub** aufrufen und bearbeiten. 

*_Hinweis_: Einige Optionen sind für Nutzer des kostenlosen Plans nicht verfügbar. Weitere Informationen zu den einzelnen Feldern findest du auf der Seite [Creating new API](https://support.smartbear.com/swaggerhub/docs/en/manage-apis/creating-a-new-api.html). 
### Öffne das Bearbeitungstool
Um die API-Einführungsseite zu erstellen, musst du die API im Bearbeitungsmodus öffnen. Das System leitet dich automatisch zum Bearbeitungstool weiter, sobald du deine API erstellt hast. Um zum Tool zurückzukehren:
1. Gehe zum Bereich **My Hub**. 
1. Klicke auf die gewünschte API.
1. Wähle im sich öffnenden Dialogfenster **Open**.
![image](https://github.com/ozhup/api_documentation_writing_sample/assets/140613069/eed969bb-f81b-4193-bfc2-24cc79591794)
Deine API wird im Bearbeitungsmodus geladen.
### Bearbeite die API-Informationsseite
Um die API-Informationsseite zu bearbeiten:
1. Klicke auf die Schaltfläche **Hide navigation**.
 ![image](https://github.com/ozhup/api_documentation_writing_sample/assets/140613069/41e2f33f-4b44-4f56-92c0-8cb0dee79ce1).
1. Wähle im linken Seitenmenü **Info** aus.
Auf der Info-Seite siehst du zwei Bereiche: Links befindet sich der Editor mit den API-Kategorien und ihren jeweiligen Werten. Rechts siehst du eine Vorschau der API-Dokumentation.
![image](https://github.com/ozhup/api_documentation_writing_sample/assets/140613069/76e25b39-9391-40a8-b2c0-3b8e28d39d2b)
Die spezifischen Codeabschnitte auf der linken Seite entsprechen den zugehörigen Feldern des Dokuments auf der rechten Seite. Du kannst den Code bearbeiten, um folgende Informationen zu ändern:
* **Einleitende Informationen**. Die Einleitung des Dokuments enthält:

  A. Informationen über den/die Server, auf dem/denen die API gespeichert ist

  B. Name und Versionsnummer der API

  C. Allgemeine Übersicht 
![image](https://github.com/ozhup/api_documentation_writing_sample/assets/140613069/55d6f48a-94bd-427d-8ce7-61d562745f07)
* **Pfade und Operationen**. Hier solltest du festlegen:

  D. Welche Operationen deine API unterstützt (GET, SET, POST, DELETE usw.)

  E. Die Pfade, über die diese API-Teile erreichbar sind (/path)

  F. Beschreibungen der Operationen
![image](https://github.com/ozhup/api_documentation_writing_sample/assets/140613069/971998a9-afaa-4ca3-ac41-c9139d851c51)
* **Parameter**. Für jede Operation solltest du die Parameter beschreiben, indem du folgende Informationen hinzufügst:

  G. Name des Parameters und seine Beschreibung

  H. Schema
![image](https://github.com/ozhup/api_documentation_writing_sample/assets/140613069/60545470-d3a7-4238-80a1-d0e630e54211)

* **API-Antworten**. Um die API-Antworten zu beschreiben, gib für jede Operation Folgendes an:
 
  I. Code und Beschreibung der Antwort
 
  J. Inhalt
 
  K. Schema 
 
  L. Beispiel
![image](https://github.com/ozhup/api_documentation_writing_sample/assets/140613069/1680d92c-f5b6-4044-bd01-452fe4238664)
### Exportiere die Dokumentation
Sobald deine API-Dokumentation fertig ist, kannst du einen Link generieren, um sie zu teilen:
1. Klicke auf die Schaltfläche **Share and collaborate**.
1. Kopiere den API-Dokumentationslink aus dem sich öffnenden Dialogfenster.
![image](https://github.com/ozhup/api_documentation_writing_sample/assets/140613069/8fa7f61a-e26f-4c8d-afaf-0af89c1b09a0)