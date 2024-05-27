### ValidateData.java
Klassen ansvarar för att validera en lista med leads från en csv-fil. Den säkerställer att dubbletter tas bort och loggas. Kollar om det finns tommma obligtoriska fält i leads listan och validerar e-post, telefonnummer och postnummer, samt loggar resultatet av valideringen. Klassen skickar också ett meddelande via e-post om valideringsresultaten.

**Klass konstruktor**
Initierar **readProperties**, **logger** och **sendMail** klass objekten och kallar på metoden **getProperies()** för att hämta properties.

**Klass metoder**
* **getProperties()**
Hämtar antalet beställda leads från propertiesfilen "conf.properties" och tilldelar antalet till int variablen **amountOrderedLeads**.
* **validateLeads()**
Denna metod startar valideringsprocessen genom att anropa de metoder som finns i klassen och som kommer beskrivas nedan. 
* **checkForDuplicate()**
Läser lead-listan från CSV-filen och kontrollerar om det finns dubbletter. Loggar och tar bort eventuella dubbletter som hittas. 
* **readValidateLeads()**
Validerar varje lead från CSV-filen. Kontrollerar om obligatoriska fält finns och om telefonnummer, postnummer samt e-post matchar regex uttryck med inbyggda metoden **Pattern.matches()**. Om det är ett trasigt lead, läggs den till i en String array lista **brokenLeads** och loggas. Annars om leaden går igenom valideringsprocessen läggs den till i String array listan **validatedLeads**.
* **sendBrokenLeads()**
Om trasiga leads hittas skickas ett epost meddelande, inklusive procentandelen och vilka leads som är trasiga. 
* **writeCorrectLeads()**
Skriver över den befintliga CSV-filen med validerade godkända leads och ersätter det ursprungliga innehållet. 
* **checkForOrderedVsCorrectLeads()**
Jämför antalet beställda leads med antalet validerade godkända leads och loggar betydande avvikelser. Skickar sedan ett e-post meddelande om skillnaden är över eller mindre än 10%.