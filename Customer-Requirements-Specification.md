# Changelog

| Version |    Date    |    Author    | Comment |
| ------- | ---------  | -----------  | ------- |
|   1.0   | 03.11.23   | Ümmühan Ay   | first one      |
|   1.1   | 04.11.23   | Ümmühan Ay, Rafael Pernas Sancho  | last for this semester      |


# Table of contents



# Goals of the project

The goal of the project is the further development of an AAS web client. There was already a predecessor group working on the project. The predecessor group provided the main features of the project such as frontend and backend, but the client still has some shortcomings that need to be addressed. Among other things, the application should be made more user-friendly by allowing support for server browsing and URL direct calls to individual AAS. In addition, it must be possible to see only the relevant information in user mode. Furthermore, the nameplate generator needs to be fixed and the submodel "Hierarchical Structures enabling Bills of Material" should be supported in the application. There should be a structured online user documentation (using mkDocs). The application should be tested against a diverse AAS server infrastructure. Lastly, the application should be set up in a user-friendly manner on the host system.

# Product environment

The AASPortal (Asset Administation Shell) is a model of the so-called digital twin and is so far the most important tool for Industry 4.0. A digital twin is the representation of a mostly physical object in reality. The image must match the physical object in terms of external characteristics. The predecessor project is based on a project of the Fraunhofer Institute.
At the beginning of the project, it was discovered that the server was not working, so we wrote to the Fraunhofer Institute on GitHub. We had to decide whether to work with the previous group's project, or to work with the AAS-project of the Fraunhofer Institute.


# Product Usage
## Use Cases

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/43f99651-6996-4020-a89c-381e41fec85a)

<sub> Use Case Diagram </sub>

Following Use Cases are defined for the Improvements:

### **<Use Case 1> Verbesserte Usability und Frontend-Weiterentwicklung**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| Der Benutzer kann schnell und effizient auf die Anwendungswerkzeuge zugreifen und diese verwalten. | Die Webapplikation. | Die Anwendung ist auf einem laufenden Server oder HEBOM installiert. | Bestehende Dashboards werden im Dropdown-Menü angezeigt. Neue Dashboards werden hinzugefügt (eine Verbindung zu HEBOM ist erforderlich). | Jeder Endbenutzer der Anwendung. | Wenn der Benutzer das Plus-Symbol drückt, wird ein neues Dashboard erstellt. Wenn der Benutzer auf das Dropdown-Menü klickt, werden alle vorhandenen Dashboards angezeigt. |

### **<Use Case 2> Unterstützung von Server-Browsing und URL-Direktaufruf**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| Der Benutzer kann den Server durchsuchen und einzelne AAS über eine Inhaltsverzeichnisnavigation oder direkte URL-Aufrufe aufrufen.| Die Webapplikation. | Die Anwendung ist auf einem laufenden Server installiert. | Der Benutzer kann den Server durchsuchen und AAS über die Inhaltsverzeichnisnavigation oder direkte URL-Aufrufe aufrufen. | Jeder Endbenutzer der Anwendung. | Wenn der Benutzer die Server-Browsing-Funktion verwendet oder eine URL direkt eingibt. |


### **<Use Case 3> Definition eines Default-“User“-Modus**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| Der Benutzer kann zwischen dem Standard-"User"-Modus und dem aktuellen "Experten"-Modus umschalten, wodurch nur wesentliche Informationen im "User"-Modus angezeigt werden. | Die Webapplikation. | Die Anwendung ist im "User"-Modus gestartet.| Die dargestellten Informationen werden auf das Wesentliche reduziert. | Jeder Endbenutzer der Anwendung. | Wenn der Benutzer den Modus von "Experten" auf "User" ändert.|



### **<Use Case 4> Integration und Verbesserung des Nameplate-Generators nach IEC 63365**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| Der Benutzer kann den Nameplate-Generator nach IEC 63365 in die Anwendung integrieren und verbessern. | Die Webapplikation. | Der Nameplate-Generator nach IEC 63365 ist verfügbar und kann in die Anwendung integriert werden. | Der Nameplate-Generator ist erfolgreich in die Anwendung integriert und verbessert. | Entwickler oder Administratoren, die für die Integration und Verbesserung des Generators verantwortlich sind. | Wenn die Integration und Verbesserung des Generators in der Anwendung durchgeführt wird. |

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/2cf40a4d-278c-4471-855e-60f98c418e44)
<sub> Languages in the project </sub>

![image](https://github.com/DerAlbaner180/TINF22F_Team-1_AAS-Webclient/assets/87496107/c11c3fd5-4af8-4528-9008-063505fd6dc3)
<sub> Changing language </sub>


### **<Use Case 5> Unterstützung des Submodells „Hierarchical Structures enabling Bills of Material“**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| Die Anwendung unterstützt das Submodell "Hierarchical Structures enabling Bills of Material". | Die Webapplikation. | Das Submodell ist in der Anwendung verfügbar und aktiviert. | Das Submodell wird erfolgreich unterstützt und ermöglicht die Erstellung von Bills of Material.| Entwickler oder Administratoren, die für die Konfiguration und Verwendung des Submodells verantwortlich sind.|Wenn das Submodell in der Anwendung aktiviert wird.|


### **<Use Case 6> Erstellung und Kontext-Verlinkung einer strukturierten Online-Benutzerdokumentation mit mkDocs**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| Die Anwendung erstellt und verlinkt eine strukturierte Online-Benutzerdokumentation mit mkDocs. | Die Webapplikation. | Die Dokumentationsstruktur ist definiert und mkDocs ist in der Anwendung verfügbar. | Die strukturierte Online-Benutzerdokumentation wird erfolgreich erstellt und verlinkt. | Entwickler oder Administratoren, die für die Erstellung und Verlinkung der Dokumentation verantwortlich sind. | Enter in the search function. |Wenn die Dokumentation erstellt und verlinkt wird.|


### **<Use Case 7> Hosting der Funktionalität im Github-Projekt**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| Die Anwendungsfunktionalität wird im Github-Projekt gehostet. | Die Webapplikation. | Das Github-Projekt ist vorhanden und die Anwendung ist bereit zum Hosting.| Die Anwendungsfunktionalität wird erfolgreich im Github-Projekt gehostet.| Entwickler oder Administratoren, die für das Hosting der Anwendung verantwortlich sind. | Wenn die Anwendungsfunktionalität im Github-Projekt gehostet wird. |


### **<Use Case 8> Test der Applikation gegen eine diverse AAS-Server-Infrastruktur**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| Die Anwendung wird gegen eine diverse AAS-Server-Infrastruktur getestet.| Die Webapplikation. | Eine diverse AAS-Server-Infrastruktur ist verfügbar und die Anwendung ist bereit zum Testen.| Die Anwendung wird erfolgreich gegen die AAS-Server-Infrastruktur getestet. | Entwickler oder Testautomatisierungsteams, die für das Testen der Anwendung verantwortlich sind. | Wenn der Test gegen die AAS-Server-Infrastruktur gestartet wird. |


### **<Use Case 9> Benutzerfreundliche Installation der Webapplikation auf dem Host-System**

| Use Case Objective | System Boundary | Precondition | Postcondition on success | Involved User | Trigger Event |
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- |
| Die Webapplikation kann benutzerfreundlich auf dem Host-System installiert werden.| Die Webapplikation.| Das Host-System ist vorbereitet und die Installationsanweisungen sind verfügbar. | Die Webapplikation wird erfolgreich auf dem Host-System installiert. | Endbenutzer oder Administratoren, die für die Installation der Anwendung verantwortlich sind.| Wenn die Installation der Webapplikation auf dem Host-System gestartet wird. |


# Goals

Here are the listed requirements of the goals:

**G1/ Get AAS by URL-Call/** 

The user can call and get an asset by its URL.

**G2/ Display Assets/** 

The assets should be displayed clearly.

**G3/ Nameplate-Generator/**

The QR-Code has to involve the correct product data and it should be possible to scan it.

**G4/ Mode Managing/**

The user sees all information of the asset in the expert mode. In the light mode, the user only sees the relevant information.

**G5/Documentation/**

It should exist a clear documenattion with mkDOcS.

**G6/Host-System/**

The application should be tested against a diverse AAS server infrastructure.

**G7/Testing aganst adiverse AAS Server Infrastructure/**

The application should be set up in a user-friendly manner on the host system.


# Other Product Characteristics

**Usability**

The Application is User friendly and has a comfort Design.

**Adaptivity**

The Application is adaptive in its formation.

**Reliablity**

The Web page should do, what it should do.