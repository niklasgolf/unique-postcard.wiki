✅ Testinstruktion: Unique Postcard – Funktionstest
Syfte: Säkerställa att vykort kan skapas, sparas, hämtas, tas bort och att funktionaliteten fungerar konsekvent vid inloggning/utloggning.

🧪 Steg-för-steg-test
1. 🔐 Logga in
Gå till webbplatsen niklasherrloff.se


Klicka på knappen "Sign in with Google".


Kontrollera att din e-postadress visas i sidhuvudet (t.ex. unique-postcard | testuser@gmail.com).



2. 📬 Skapa ett vykort
På högra sidan i formuläret:


Fyll i Recipient: Mormor


Fyll i Address: Sundsvägen 12, 392 34 Kalmar


Fyll i Message: Hej mormor! Jag hoppas du har det bra!


Välj en bild till vykortet, dvs en bild-url


Klicka på "Save to Database".



3. ✅ Verifiera att vykortet sparats
Gå till sidan "all-postcards" (offentlig feed).


Leta upp det vykort du nyss skapade.


Kontrollera att följande visas korrekt:


Rätt bild


Rätt mottagare


Rätt adress


Rätt meddelande



4. 🚪 Logga ut
Gå tillbaka till edit-sidan.


Klicka på "Logga ut".


Kontrollera att sidhuvudet nu visar: unique-postcard | guest.



5. 🔍 Kolla vykort som utloggad
Gå till "all-postcards" igen.


Bekräfta att ditt vykort fortfarande visas även om du är utloggad.



6. 🔄 Logga in igen
Gå till edit-sidan.


Klicka på "Sign in with Google".


Kontrollera att din e-postadress visas i sidhuvudet.



7. 📌 Kontrollera att vykortet finns kvar
Gå till "all-postcards".


Leta upp vykortet du skapade tidigare.


Bekräfta att all information (bild, text, mottagare, adress) fortfarande visas korrekt.



8. 🗑️ Radera vykortet
Klicka på "Delete"-knappen för just ditt vykort.


Bekräfta att en bekräftelsealert visas, klicka på OK.


Kontrollera att vykortet försvinner från listan.



9. 🔄 Verifiera att vykortet är raderat
Ladda om sidan "all-postcards".


Kontrollera att vykortet inte längre finns kvar.



10. 🚪 Logga ut
Klicka på "Logga ut".


Kontrollera att sidhuvudet visar: guest.



11. 🔐 Logga in en sista gång
Logga in igen med samma konto.


Gå till "all-postcards".


Bekräfta att vykortet fortfarande är borta.



✅ Testet är godkänt om:
Vykortet sparas korrekt efter skapande.


Det visas som inloggad men inte som utloggad.


Det raderas korrekt med bekräftelse.


Det inte längre visas efter radering.


Alla steg fungerar lika efter utloggning och ny inloggning.



