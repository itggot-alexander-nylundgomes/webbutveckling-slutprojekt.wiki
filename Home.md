## 2019-05-27
# Vad gick bra?
Jag blev nästan färdig med den nya och förbättrade store-sidan till mobilversionen. Den blev skitsnygg och fungerar utmärkt på alla enheter. Jag lärde mig ett bra knep för att mörka ner background-image vilket gjorde att även fast bilderna är små, så sticker de tydligt ut. Detta är också tack vare den vita skuggningen. Dock är bilderna väldigt små och jag hade velat kunna ha ett sätt som förstorar och öppnar ett bildgalleri med alla bilderna som visas fast i mycket större skala. Detta är dok ganska mycket mer jobb så jag vet inte om det är värt att prioritera. På min sida finns det flera bilder som tekniskt är för stora på vissa enheter vilket gör att sidan laddar in mer data än vad som egentligen behövs för vissa enheter. Detta har jag valt att göra med mening dock eftersom det blir väldigt snyggt på alla enheter. Det tydligaste exemplet på detta är den rosa blommiga bakgrunden på första sidan. 

# Vad gick sämre?
Det var extremt svårt att få store-sidan att fungera på alla enheter. Antingen försvann huvud delen av produktsidorna, alltså bilderna och texten eller så var bakgrundsbilderna jättesmå och såg bara fult ut. Jag löste detta genom att sätta max-width 500px på bakgrundsbilderna (vilket är det normala för bilderna) och sedan width: inherit. Detta löste problemet och det fungerar nu utmärkt. Dock tror jag att marginen hos main sidan är lite skev vilket stör jättemycket. Det är typ 2px skillnad men när man väl ser det är det omöjligt att slita blicken från. Detta borde dock inte vara så svårt att fixa.

# Vad ska du göra nästa gång?
Fortsätta göra färdigt store sidan, kanske finslipa produktsidorna lite grann och kanske kanske göra en snyggare version av bibliotekssidan. 

## 2019-05-26
# Vad gick bra?
Jag har strukturerat upp arbetet som jag behöver göra i delkategorier. Dessa är följande:
1. Fonter
- välja ut olika fonter, både seriffer och sans seriffer
-skriva mer information på spelsidorna
-lägga padding på text och hitta information hur man stilar texten på ett bra sätt

2. Fler komponenter
- lägga till footer på alla sidor
- Lägga till en about sida
- lägga till en "liknande artiklar" meny
- skapa bildgallerier

3. Anpassning av bilder
- kolla igenom så att alla har rätt storlekar och passande namn
- ändra till rätt filformat där det blivit fel
- skriva rätt enheter, på vissa ställen måste bilderna vara skrivna i pixlar för att undvika att de dras ut
- fler bilder

4. Klasser
- strukturera upp all HTML samt CSS
- ändra klassnamn där det behövs
- använda smarta selectorer för att minska antalet klasser och ids. 

5. Anpassa bra för enheter
- se till så att alla sidor funkar på responsive läget

Jag lyckades bocka av vissa delar på min lista som t.ex vissa delar på punkt 3. Jag har mest fokuserat på del 2 och har kommit en bra bit på vägen. Dock tar det lång tid för att få allt och funka på alla enheter. 

# Vad gick sämre?
Allt tar väldigt lång tid vilket är mitt största problem just nu. Jag har märkt att margin auto funkar väldigt dåligt på många ställen, speciellt på enheter med korta breddar.

# Vad ska jag göra nästa gång? 
Försöka bli klar med punkt två vilket är den tyngsta delen i arbetet.


## 2019-05-12
# Vad gick bra?
Jag utvecklade majoriteten av första sidan till pc-versionen. Jag använda mig av hover i menyn vilket blev väldigt snyggt. 

# Vad gick sämre?
Jag hann inte med ens i närheten av vad jag skulle gjort. De andra sidorna är helt oanvändbara på pc versionen och det går inte att lösa med de cirka 10 min jag har kvar innan deadlinen. Jag hade inga större problem dock. Först var det mycket som låg huller om buller i pc versionen men jag gav de element som endast skulle finnas på mobil verisonen en egen klass och stängde av dom med "display: none;". Där de behövs är de påsatta med "display:block;"

# Vad ska du göra nästa gång?
Med tanke på att det inte finns någon tid kan jag inte göra så mycket. Annars hade jag vidareutvecklat pc versionen och rensat upp och städat min kod.

## 2019-05-10
# Vad gick bra?
Jag gjorde nästan färdigt hela min mobilversion av appen. Majoriteten av bildbehandlingen är genomförd och det som saknas nu är store-sidan. Jag lyckades också lösa mitt problem med dropwdown menyn. För att lösa problemet skapade jag en till header som saknade menyn och gav den position absolute. Sedan gav jag den ett högt z-index och placerade den ovanför menyn. Detta ger illusionen om att menyn ligger bakom headern när den riktiga headern egentligen bara ligger bakom.

# Vad gick sämre?
Jag kom inte så långt som jag behövde göra.

# Vad ska jag göra nästa gång?
Göra färdigt mobilversionen, lösa dropwdown menyn samt starta pc versionen.

## 2019-05-09
# Vad gick bra?
Jag lyckades rensa upp mitt extremt komplicerade nätverk av z-index och insåg att min tanke om att ha dropdown menyn i profilikonen inte kommer funka utan alla z-index. Därför har jag valt att placera menyn utanför headern. Detta löser alla problem jag haft med z-index men leder mig till ett nytt problem jag måste ta hand om. Det är hur jag ska placera menyn på ett bra sätt så den är precis under ikonen, oavsett vilken enhet man använder. Jag vill inte definera platsen med hjälp av hårdkodade pixel margins, dock kan jag använda mig av ett grid i headern som är identiskt med ett grid under. Där kan jag definera placeringar med hjälp av procent och på så sätt undvika hårdkodade pixel placeringar.

# Vad gick sämre?
Mina lösningar öppnade upp nya problem, dock är det problem som är lite lättare att lösa. Jag började även utveckla spel sidorna som användaren har köpt. Jag försökte göra en launcher knapp med en JS funktion där, vid ett tryck, skulle kolla dens inre html och jämföra den i en if sats. Därefter beroende på vilket svar den får, skulle den visa en laddnings animation som sedan visar ett felmeddelande. Detta funkade dock inte och jag har inte den blekaste aning varför då jag i tidigare projekt lyckats utan problem med nästan exakt samma funktion.

#Vad ska jag göra nästa gång?
Fortsätta utveckla sidorna, lösa js funktionen och utveckla färdigt headern.

##2019-05-09
#Vad gick bra?
Jag löste alla problem jag hade tidigare och har för tillfället inga problem att lösa i framtiden. 

# Vad gick sämre?
Jag kom inte så långt som jag behövde komma. Jag har en lång väg kvar trots att det är lite tid kvar.

#Vad ska jag göra nästa gång?
Utveckla store sidan, bildredigera samt göra pc versionen.

## 2019-05-06
# Vad gick bra?
Jag fortsatte utveckla bibliotekssidan. Jag fick länkar att fugera som dom ska på ikoner men inte text av någon anledning.

# Vad gick sämre?
Jag lyckades inte få till länkarna i dropdown menyn att fungera. Dessutom höll github på och jag trodde att jag förlorat hela arbetet men det löste sig.

# Vad ska jag göra nästa gång?
Få till länkarna!

2019-05-05
# Vad gick bra? 
Jag fick till dropwdown menyn på ett bra sätt som jag ville. Den ligger nu bakom headern men fortfarande framför framside bilden. Detta tog extremt mycket tid förra gången och var en grej som tog väldigt lång tid att fixa. Problemet var att menyn har en position absolute medans framside bilden inte hade en bestämd position. Jag fattad aldrig varför det inte funkade förra gången eftersom jag tyckte att alla z-index var rätt (vilket dom egentligen var) men nu visade sig då att problemet var positioneringen. För att lösa detta behövde jag bara ge framside bilden "position: relative" och så var det löst. Jag lyckades även få till "Populära spel" menyn på ett ok sätt. Jag vill ju att när man trycker på "mera" knappen så ska det komma massa fler artiklar. Jag krävde dock att transition skulle fungera men detta blev problematiskt eftersom lådan som alla artiklar ligger i hade först en fixerad höjd men blev sedan tack vare en js funktion tilldelad en klass med "heigth: auto". Här justeras då höjden till att passa alla artiklar och användaren får känslan att massa fler artiklar kommer fram ur tomma intet. Detta blev problematiskt eftersom det inte går att använda transition på auto-höjd, man måste ha ett bestämt värde. Jag googlade på det och det visade sig att det enda sättet för att få samma effekt är att skriva en stor del js. Vet ej om jag har tid för tid, just nu har jag fixerade värden vilket funkar ok men heigth auto hade varit mycket bättre då man kan lägga till fler artiklar utan att skriva om massa kod.

# Vad gick sämre?
Det jag hade problem med var som sagt artikel-sidan men också länkar. Jag har försökt länka till andra sidor av hemsidan med hjälp av a taggen men inget funkar. Jag har absolut ingen aning vad som kan orsaka detta. Länken är blå vilket tyder på att den "vet" att den är en länk, om jag följer länken så kommer jag till rätt sida och jag har jämfört med tidigare projekt (vilket länkarna är identiska till) men ändå så funkar det inte.

# Vad ska jag göra nästa gång?
Lösa mitt problem med länkarna och skapa nästa sida till hemsidan.

## 2019-05-01
# Vad gick bra?
Jag lyckades få till menyn på nästan exakt det sättet jag ville. Det jag ska försöka ändra nästa gång är att placera menyn rätt, alltså under headern. 

#Vad gick mindre bra?
Det tog onödigt mycket tid att få meny att fungera och därmed förlorade jag runt 45 min som jag kunde lagt på annat. 

#Vad ska du göra nästa gång?
Göra färdigt menyn, göra första sidan snyggare och börja utveckla de andra sidorna som hemsidan ska bestå av.

## 2019-05-01
# Vad gick bra?
Jag började koda första sidan. Jag lyckades få till väldigt bra lösningar på vissa delar ex headerns ikoner. Jag skrev deras css på ett sätt som gör det extremt lätt ifall jag skulle vilja lägga till fler ikoner. Hade jag velat detta hade jag inte ens behövt skriva någon ny css. Detta lyckades jag med genom paddings och att positionera ikonerna med float istället för att positionera dom med ex left: 100%; eller liknande. 

# Vad gick mindre bra?
Jag fick väldigt mycket problem med menyns transitions. De funkar inte som de ska och dessutom utvidgas sidan pga menyns positionering. Jag tror att det kan ganska lätt lösas med att sätta overflow-x till hidden. Dock testade jag det på bodyn men utan resultat. 

# Vad ska jag göra nästa gång?
Lösa de ovanstående problemen och vidareutveckla sidan.

## 2019-04-25
# Vad gick bra?
Jag kom väldigt långt med skisserna men inte riktigt hela vägen.

# Vad gick mindre bra?
Att veta vad jag skulle göra med alla pixel real estate på desktop versionen. Jag fick dock insperation från lite olika ställen och fick till en bra mall på det hela.

# Vad ska jag göra nästa gång?
Göra färdigt skisserna.

## 2019-04-11
# Vad gick bra?
Jag kom igång med designen och fick en held del av skiss arbetet gjort. 

# Vad gick mindre bra?
Det var svårt att välja vilka färger jag ville använda till sidan men har för tillfället en bas, den kan dock kommas att ändras. Det var också extremt svårt att komma igång men nu är den tuffaste delen gjord iallafall.

# Vad ska jag göra nästa gång?
Fortsätta på skisserna.

## 2019-04-04

# Vad gick bra?
Inte mycket, jag kom på några olika ideer till en hemsida men inget som verkar kul eller intressant.

# Vad gick sämre?
Jag kom inte på vad jag ville göra.

# Vad ska jag göra nästa gång?
Börja skissa på en ide som jag ska komma på under tiden.