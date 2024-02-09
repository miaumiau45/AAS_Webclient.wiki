# 1. Introduction
The purpose of this document is to provide a detailed description of the software architecture of the AAS-Webclient.

2.Scope

2.1 System Overview
The system provides the user with a graphical user interface with the possibility of sorting products and filtering them by properties. There is a possibility that the user can include his own products by adding his own server.

3. Overall Description

4. Analyse of the Problems

Following Problems were found:

1. Mapping error for retrieved shells
The application retrieves shell objects, but can not properly map and therefore show them.

2. No clear error descriptions
When an error occurs the user is left in the dark as to why certain functions (such as mapping the objects) can not be executed.

3. AAS-Call through URL is not possible
As of now specific shells can not be displayed by simply calling them with their URL.

4. Donwloading is not possible

3. Use Cases
| Use ID | Description | Involved roles | System boundary | Precondition | Postcondition on success |Trigger event|
| ------------------ | --------------- | ------------| ------------------------ | -------------| ------------- | -------------|
| Der Benutzer kann zwischen dem Standard-"User"-Modus und dem aktuellen "Experten"-Modus umschalten, wodurch nur wesentliche Informationen im "User"-Modus angezeigt werden. | Die Webapplikation. | Die Anwendung ist im "User"-Modus gestartet.| Die dargestellten Informationen werden auf das Wesentliche reduziert. | Jeder Endbenutzer der Anwendung. | Wenn der Benutzer den Modus von "Experten" auf| "User" ändert.|