
***

### ValidateData.java
Klassen ansvarar för att validera en lista med leads från en csv-fil. Den säkerställer att dubbletter tas bort och loggas. Kollar om det finns tommma obligtoriska fält i leads listan och validerar e-post, telefonnummer och postnummer, samt loggar resultatet av valideringen. Klassen skickar också ett meddelande via e-post om valideringsresultaten.

**Konstruktor**

* Initierar **readProperties**, **logger** och **sendMail** klass objekten och kallar på metoden **getProperties()** för att hämta properties.

**Metoder**
* **getProperties()**\
Hämtar antalet beställda leads från propertiesfilen "conf.properties" och tilldelar antalet till int variablen **amountOrderedLeads**.

* **validateLeads()**\
Denna metod startar valideringsprocessen genom att anropa de metoder som finns i klassen och som kommer beskrivas nedan. 

* **checkForDuplicate()**\
Läser lead-listan från CSV-filen och kontrollerar om det finns dubbletter. Loggar och tar bort eventuella dubbletter som hittas. 

* **readValidateLeads()**\
Validerar varje lead från CSV-filen. Kontrollerar om obligatoriska fält finns och om telefonnummer, postnummer samt e-post matchar regex uttryck med inbyggda metoden **Pattern.matches()**. Om det är ett trasigt lead, läggs den till i en String array lista **brokenLeads** och loggas. Annars om leaden går igenom valideringsprocessen läggs den till i String array listan **validatedLeads**.

* **sendBrokenLeads()**\
Om trasiga leads hittas skickas ett epost meddelande, inklusive procentandelen och vilka leads som är trasiga. 

* **writeCorrectLeads()**\
Skriver över den befintliga CSV-filen med validerade godkända leads och ersätter det ursprungliga innehållet. 

* **checkForOrderedVsCorrectLeads()**
Jämför antalet beställda leads med antalet validerade godkända leads och loggar betydande avvikelser. Skickar sedan ett e-post meddelande om skillnaden är över eller mindre än 10%.

***

### ApiLeadsChecker.java
Ansvarar för att räkna antalet leads i en CSV-fil och från ett API-anrop. Den jämför dessa räkningar för att avgöra om det finns nya leads att skicka till Dolibarr. Klassen använder Singleton-mönstret för att säkerställa att endast en instans av klassen används.

**Privat konstruktor**
* Konstruktorn är privat för att säkerställa att instansiering från andra klasser inte är möjlig, så att endast singleton-instansen används. I konstruktorn initieras logger-objektet.

**Metoder**

* **static ApiLeadsChecker getInstance()**\
Skapar och/eller returnerar singleton-instansen av ApiLeadsChecker.

* **countLeadsInCsv(String filePath)**\
Läser och räknar antalet rader (leads) i CSV-filen, exklusive header-raden.

* **countLeadsInApi(Document document)**\
Använder ett Document-objekt för att extrahera och räkna antalet lead-element från API-anropet

* **Boolean checkingForNewLeads()**\
Jämför antalet leads i CSV-filen med antalet leads från API-anropet. Om antalet är olika, sätts **newLeads** boolean variablen till true, annars till false

***

### GetData.java
Klassens syfte är att hämta data från webscraper genom ett API-anrop, spara leads-datan till en CSV-fil och hanterar loggning samt e-postnotifieringar vid fel. Den jämför även antalet leads från tidigare och nuvarande API-anrop.

**JAR-fil som behövs: mysql-connector-j-8.3.0.jar**
Är en Java-biblioteksfil som fungerar som en JDBC-driver (Java Database Connectivity) för att möjliggöra kommunikation mellan en Java-applikation och en MySQL-databas.
I detta projekt används den för att kunna koppla upp till dolibarrs databas för att skicka in leads.\

**Konstruktor**
* Initierar **logger**, **readProperties** och **sendMail** klass objekten och kallar på metoden **initialize()** för att hämta properties.

**Metoder**

* **initialize()**\
När denna funktion anropas så läses API-egenskaper in från propertiesfilen "conf.properties" och tilldelar egenskaperna till String variabler.

* **establishConnection()**\
Skpapr en anslutning till webscraper API och hanterar svarskoden. Vid framgångsrikt svar kallas metoden **WriteToCSV()**.

* **WriteToCSV()**\
Hämtar data från API, skriver datan till en CSV-fil, och räknar antalet leads både i CSV-filen och från API-anropet. Vid första API-anropet skapas CSV-filen, annars kontrolleras och räknas leads.

* **String getElementTextContent(Element element, String tagName)**\
Hämtar textinnehållet för ett specifikt taggnamn från ett XML-element. **element** tar emot ett XML-elementet som innehåller taggen. **tagName** tar emot namnet på taggen vars innehåll ska hämtas.

* **boolean doesFileExist()**\
Kontrollerar om CSV-filen existerar. Returnerar true om filen existerar, annars false och används för att avgöra om det är första gången API-anropet görs eller om leads CSV-filen redan finns.

***

##JAR filer installation

För detta projekt är JAR-filerna redan kopplade och redo att användas men om det skulle den ej skulle fungera, följ dessa steg:\

**Lägg till JAR-filen i Eclipse Projektets Bibliotek (gäller för samtliga JAR-filer):**

* Högerklicka på projektet i Project Explorer.
* Välj Build Path -> Configure Build Path.
* Klicka på fliken Libraries.
* Klicka på Add External JARs.
* Navigera till platsen där jar filerna finns (ProofOfConcept/lib) och välj den.