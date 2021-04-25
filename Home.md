25/4 2021
Första inlämning! Jag lyckades få till det mesta kring slutet, har ett fungerande inloggningsystem med PWDigest. Kan även skapa, ändra och ta bort ens egna bloggar som man även kan se om man loggar in. Har i nuläget 1 en till många relation men saknar tyvär är relationstabell. Jag hoppas att jag kan få lite feedback på det jag har en så länge men också att jag får reda på vad som ska göras härnäst. I nuläget är det som måste göras följande:
* Yardoc
* Motstånd mot hackningsförsök (cooldown/timeout)
* En relationstabell och en till "en till många" relation
* Möjligtvis nån css

15/4 2021
Nu har jag fixat så att jag selectar rätt element i rätt tabeller i min databas. Jag har lärt mig om inner join och kan nu SQL syntax relativt bra. Gällande den råa kodningen gjorde jag inte några märkvärdiga framsteg, men desto vanare jag blir med ämnet och dess syntax desto snabbare kommer det gå när jag sätter mig ner under veckan och jobbar på under en längre session. Nästa tillfälle blir det att göra klart första sidan helt och hållet och hela inloggningssystem. Tillfället efter det ska allt bli klart förrutom möjligtvis några mindre detaljer som css, dokumentation, lösenordskryptering, CRUD, etc.

25/3 2021
Idag lyckades jag lista alla bloggar som finns i min databas, kommer behöva begränsa det i framtiden så inte sidan blir oändligt stor och långsam. Förstår mig på slim mycket mer. Jag påbörjade med att försöka koppla ett användarnamn på vardera blogg så att man kan se vem som skrivit den och även kunna gå in på användarens profil för att se alla ens bloggar. Det svåraste med detta var att förstå hur man gör, vilket jag nu förstår, bortsett från det kommer det att gå snabbt nu framöver. Nästa lektion och förhoppningsvis under lovet kommer jag att färdigställa första sidan och börja länka ihop alla bloggar med en användares egna sida samt att man ska kunna klicka in på en blogg för att läsa just den. Efter det är det endast login/register, CRUD, lösenordskryptering och lite css som behövs

11/3 2021
Påbörjade kodningen i app.rb med att koppla databasen och försökte komma åt alla bloggar som ska printas ut på första sidan. Satt även med slim filen men hade främst problem med app.rb. Fick ett par error meddelanden som jag inte förstod, troligtvis handlade det om något grovt syntax fel, men jag löste det genom att använda mig av post istället för get, försöker fortfarande förstå mig på exakt när man ska använda vad. Problemet nu är att lista alla bloggar och det har med en odefinierad variabel att göra som jag försöker lösa genom att kolla på tidigare uppgifter. Efter den är löst kommer jag styla så att bloggarna visas på ett snyggt sätt och att de ska vara klickbara.

4/3 2021
Skapade databasen med tabeller som user, blogg, pictures. Alla som har varsitt ID och namn/titel. Jag var tvungen att gå tillbaka och kolla på videor hur man skapade en databas från todo applikationen men löste det. Nästa gång ska jag köra igång ordentligt med huvudsidan som visar flödet. Därifrån ska jag försöka skapa funktionen till att logga in, registrera sig och skapa bloggar.

4/2 2021
Skapade filerna och försökte uppdatera minnet på hur man strukturerade alla filer samt lite kring databasen. Hittade förra uppgiften och kunde plocka lite därifrån.

11/2 2021
Försökte få till databasen men det kändes segt och rörigt så fick inte jättemycket gjort. Kommer kolla lite extra inför nästa lektion för att kunna öka produktiviteten då.