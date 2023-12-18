INFORMATIKOS FAKULTETAS

T120B165 Saityno taikomųjų programų projektavimas

Projekto „FlavorFare“ ataskaita

KAUNAS 2023

Turinys

# Sprendžiamo uždavinio aprašymas

# Sistemos paskirtis

Projekto tikslas – Suteikti žmogui platformą, kurioje jis galėtų rezervuoti staliukus restorane. Taip pat palengvinti darbą administratoriui, kuriam nereikėtų pačiam valdyti staliukų rezervacijas ir patikrinti jų užimtumą.

Veikimo principas – pačią kuriamą platformą sudaro dvi dalys: internetinė aplikacija, kuria naudosis svečiai, nariai ir administratoriai, bei aplikacijų programavimo sąsaja (angl. trump. API).

Svečias galės peržiūrėti laisvų staliukų sąrašą ir ieškoti staliukų pagal savo poreikius. Taip pat galės prisiregistruoti prie svetainės, kad taptų nariu ir gautų visas nario privilegijas. Narys galės daryti viską, ką gali daryti svečias, bei rezervuoti staliukus restorane. Administratorius galės valdyti visus išteklius tokius kaip naudotojus, staliukus ir rezervacijų įrašus.

Taikomosios srities objektai:

Naudotojas (User): Naudotojas yra asmuo, kuris registruojasi ir prisijungia prie sistemos. Kiekvienas naudotojas turi unikalų identifikatorių, vardą, el. paštą ir slaptažodį. Naudotojai gali būti klasifikuojami į tris kategorijas: svečias, narys ir administratorius.

Restoranas (Restaurant): Tai yra vieta, kurioje yra staliukai. Restoranas turi adresą, staliukų sąrašą, darbo laiką ir kitą susijusią informaciją.

Stalas (Table): Tai yra objektas, kurį galima rezervuoti. Kiekvienas stalas turi unikalų identifikatorių, vietų skaičių ir kitą susijusią informaciją.

Rezervacija (Reservation): Rezervacijos įrašas dokumentuoja stalo rezervavimo procesą. Kiekvienas įrašas turi unikalų identifikatorių, naudotojo identifikatorių (kuris rezervavo stalą), stalo identifikatorių, rezervacijos datą ir laiką.

Hierarchiniai ir prasminiai ryšiai tarp objektų:

Naudotojas ir Rezervacija: Kiekvienas naudotojas gali turėti daug rezervacijų, tačiau kiekviena rezervacija yra susijusi tik su vienu naudotoju.

Restoranas ir Stalas: Kiekvienas restoranas turi daug staliukų, tačiau kiekvienas stalas priklauso tik vienam restoranui.

Stalas ir Rezervacija: Kiekvienas stalas gali būti rezervuojamas daug kartų, todėl gali turėti daug rezervacijų. Tačiau kiekviena rezervacija yra susijusi tik su vienu stalu.

# Funkciniai reikalavimai

Neregistruotas sistemos naudotojas galės:

Peržiūrėti platformos reprezentacinį puslapį;

Peržiūrėti visų restoranų sąrašą;

Peržiūrėti pasirinktos dienos/laiko laisvus staliukus;

Prisiregistruoti prie internetinės aplikacijos;

Prisijungti prie internetinės aplikacijos;

Registruotas sistemos naudotojas galės:

Atsijungti nuo internetinės aplikacijos;

Rezervuoti staliuką restorane;

Atšaukti savo rezervaciją;

Peržiūrėti savo rezervacijas

Pakeisti komentarą rezervacijos

Atšaukti rezervacija.

Administratorius galės:

Skaityti/Redaguoti/Ištrinti Rezervacijas;

Pridėti//Redaguoti/Ištrinti Staliukus restorane;

Pridėti/Redaguoti/Ištrinti Restoranus;

# Sistemos architektūra

Sistemos sudedamosios dalys:

Kliento pusė (ang. Front-End) – naudojant React.js su Material UI;

Serverio pusė (angl. Back-End) – naudojant .NET 7. Duomenų bazė – MS SQL.

Sistemos talpinimui yra naudojamas DigitalOcean serveris. Kiekviena sistemos dalis yra diegiama tame pačiame serveryje. Internetinė aplikacija yra pasiekiama per HTTPS protokolą. Šios sistemos veikimui (pvz., duomenų manipuliavimui su duomenų baze) yra reikalingas FlavorFare API, kuris pasiekiamas per aplikacijų programavimo sąsają. Pats FlavorFare API vykdo duomenų mainus su duomenų baze - tam naudojamas Entity Core Framework ORM.

# Sistemos naudotojo sąsaja

Sistema yra sukurta užsirezervuoti vietą restorane. Galima pasirinkti skirtingus dydžio stalus jeigu restorane jie yra. Sistemos puslapis yra pasiekiamas viešai adresu . Užkrovus puslapį yra matomi visi restoranai ir antraštėje galima prisijungti/registruotis prie svetainės.

# Išvados

Per projektą buvo išmokta kurti API su autentikavimų ir autorizacija naudojant C# kalba. Taip pat pasinaudojant React su Javascript ir Material UI buvo sukurtas puslapis, kuriame išmokome panaudoti mūsų parašyta API. Ant galo buvo patalpintas API su duombaze ir puslapių į internetą. Taigi išmokome nuo 0 padaryti pilnai veikiančia svetainę kurią gali naudotis visi žmonės turintis internetą.

