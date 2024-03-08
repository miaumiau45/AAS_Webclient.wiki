# 1. Einleitung
Dieses Dokument beschreibt die Architektur des AAS-Webclients, einer Webanwendung zur Verwaltung von Assets und Generierung digitaler Namensschilder gemäß den DIN-Standards. Die Architektur wurde entwickelt, um die Qualitätssicherungsattribute Maintainability, Performance, Compatibility und Reliability zu erfüllen.

# 2. Umfang
Der AAS-Webclient ermöglicht die Verwaltung von Assets über eine Benutzeroberfläche und die Generierung digitaler Namensschilder basierend auf den bereitgestellten Asset-Daten. Der Benutzer kann entweder direkt Asset-Daten eingeben oder auf einen AAS-Server verweisen, um die erforderlichen Daten abzurufen.

# 3. Systemüberblick
## 3.1 Umgebung
Der AAS-Webclient ist eine clientseitige Single-Page-Anwendung, die mit React.js entwickelt wurde. Die Anwendung kommuniziert über HTTP(S) mit einem RESTful (?) API-Backend, das die erforderlichen Daten von einem externen AAS-Server abruft.

## 3.2 Softwareumgebung
Die Anwendung wurde mit React.js entwickelt und verwendet JavaScript für die Logik und CSS für das Styling. Zusätzlich wurde das Framework Bootsrap verwendet zur weiteren Gestaltung.

# 4. Architektur
## 4.1 Architekturkonzept
Der AAS-Webclient folgt einem clientseitigen Architekturkonzept, bei dem React.js für die Benutzeroberfläche verwendet wird. Die Anwendung kommuniziert über HTTP(S) mit einem RESTful (?) API-Backend, das die erforderlichen Daten von einem externen AAS-Server abruft.
Die Speicherung erfolgt mit JSON in einer speziell dafür vorgesehen Datei.

## 4.2 Architekturmodell
Der AAS-Webclient ist in mehrere Komponenten unterteilt, die jeweils spezifische Funktionen erfüllen:
•	Header: Enthält das Header-Element der Anwendung mit dem Namen und dem aktuellen Server. (Bereits implementiert)
•	Filter: Ermöglicht es Benutzern, Assets anhand bestimmter Kriterien zu filtern. (Implementierung erforderlich)
•	ItemView: Zeigt eine Liste von Assets an und ermöglicht Benutzern die Auswahl eines Assets. (Bereits implementiert)
•	AssetBody: Zeigt detaillierte Informationen zu einem ausgewählten Asset an. (Bereits implementiert)
•	ServerMenu: Stellt eine Dropdown-Liste zur Auswahl des AAS-Servers bereit. (Bereits implementiert)

# 5. Systemdesign
Das Systemdesign umfasst die folgenden Aspekte:
•	Benutzeroberfläche: Die Benutzeroberfläche ist intuitiv gestaltet und ermöglicht es Benutzern, mit der Anwendung zu interagieren. (Teilweise implementiert)
•	Datenverarbeitung: Die Anwendung verarbeitet die von Benutzern eingegebenen Daten sowie die von externen AAS-Servern abgerufenen Daten, um digitale Namensschilder zu generieren. (Implementierung erforderlich)
•	Kommunikation: Die Anwendung kommuniziert über HTTP(S) mit einem externen AAS-Server, um Asset-Daten abzurufen und zu speichern. (Teilweise implementiert)

# 6. Schnittstellen
## 6.1 Benutzeroberfläche
Die Benutzeroberfläche des AAS-Webclients ist über einen Webbrowser zugänglich und ermöglicht es Benutzern, mit der Anwendung zu interagieren.

## 6.2 Backend-Schnittstelle
Das Backend des AAS-Webclients stellt ein RESTful (?) API bereit, über das Benutzer mit dem System interagieren können. Das Backend ist mit JavaScript implementiert. Daten werden in einer JSOn-Datei gespeichert.

# 7. Datenfluss
Der Datenfluss im AAS-Webclient umfasst die folgenden Schritte:
1.	Der Benutzer greift über einen Webbrowser auf die Benutzeroberfläche zu.
2.	Die Benutzeroberfläche interagiert mit dem Backend über das RESTful API, um Daten abzurufen und zu speichern.
3.	Das Backend kommuniziert mit externen AAS-Servern, um Asset-Daten abzurufen und darzustellen.
4.	Die Benutzeroberfläche wird aktualisiert, um die abgerufenen Asset-Daten anzuzeigen und dem Benutzer die Auswahl von Assets zu ermöglichen.

# 8. Speicherung
Daten können in einer lokalen JSON Datei gespeichert werden. Diese wird beim Start der Anwendung ausgelesen und im Webclient angezeigt. Erfolgen Änderungen wird auch die JSON Datei geändert.

# 9. Fazit
Die Architektur des AAS-Webclients wurde entwickelt, um eine effiziente Verwaltung von Assets über eine benutzerfreundliche Benutzeroberfläche zu ermöglichen. Durch die Verwendung von React.js für die Benutzeroberfläche und eines RESTful API-Backends wird eine modulare und skalierbare Architektur gewährleistet, die den Anforderungen des Projekts entspricht.
