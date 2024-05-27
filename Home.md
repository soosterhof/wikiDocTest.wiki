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

### ApiLeadsChecker.java
Ansvarar för att räkna antalet leads i en CSV-fil och från ett API-anrop. Den jämför dessa räkningar för att avgöra om det finns nya leads att skicka till Dolibarr. Klassen använder Singleton-mönstret för att säkerställa att endast en instans av klassen används.

**Privat konstruktor**
* Konstruktorn är privat för att säkerställa att instansiering från andra klasser inte är möjlig, så att endast singleton-instansen används. I konstruktorn initieras logger-objektet.

**Metoder**

* **static ApiLeadsChecker getInstance()**\
Skapar och/eller returnerar singleton-instansen av ApiLeadsChecker.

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