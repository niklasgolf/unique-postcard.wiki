> 🧪 **Testspecifikation – Unique Postcard**

Testspecifikationen visar hur testningen ska gå till och hur testning genomförs.

### Angreppssätt för testning

- **Testfall baserade på krav:** Systemets funktionalitet testas utifrån specificerade krav.
- **Negativ testning:** Ej relevant i nuvarande version men planeras i framtida iterationer.
- **Automatiserad testning:** Inte implementerat i detta projekt, men projektets kod finns tillgänglig här: [GitLab-projektet](https://gitlab.lnu.se/1dv613/student/nh222zn/projects/postcard)
- **Explorativ testning:** Har tillämpats under utvecklingens gång för att hitta oväntade beteenden.
- **Användartester:** Genomförs som manuella steg-för-steg-tester enligt nedan.

---

## 🧭 Testplan

I projektet används huvudsakligen **manuella tester**. Testningen fokuserar på funktionella krav från Version 1. Testerna körs i webbläsare via sajten [niklasherrloff.se](https://niklasherrloff.se).

- **Teststrategi:** Manuell systemtestning utifrån användarflöden och krav
- **Testverktyg:** Webbläsare, Google Auth, Firestore GUI
- **Testmiljö:** Publik webbapp distribuerad via GitLab Pages, frontend byggd i Next.js/React, backend via Firebase

---

## 🧪 Testsvit – UC1: Hantering av vykort

Testsviten kontrollerar funktioner för att skapa, visa, spara, radera och visa vykort både inloggat och utloggat.

### TC1.1 – Skapa och spara vykort
- **Referens till krav:** Användaren ska kunna skapa, spara och förhandsgranska vykort.
- **Indata:**  
  - Mottagare: Mormor  
  - Adress: Sundsvägen 12  
  - Meddelande: "Hej mormor!"  
  - Bild-URL: valfri
- **Utdata:** Vykortet visas i offentlig feed med korrekt innehåll
- **Teststeg:**
  1. Logga in med Google
  2. Fyll i formulär med mottagare, adress, meddelande och bild
  3. Klicka på "Save to Database"
  4. Gå till "all-postcards" och verifiera att vykortet finns och innehållet stämmer

### TC1.2 – Visa vykort utan inloggning
- **Referens till krav:** Offentliga vykort ska vara synliga för alla
- **Indata:** Ingen (utloggad användare)
- **Utdata:** Samma vykort visas i feed även utloggad
- **Teststeg:**
  1. Logga ut
  2. Gå till "all-postcards"
  3. Kontrollera att vykortet fortfarande syns

### TC1.3 – Radera vykort
- **Referens till krav:** Användaren ska kunna ta bort vykort från databasen
- **Indata:** Klick på "Delete" för det egna vykortet
- **Utdata:** Vykortet försvinner från feeden
- **Teststeg:**
  1. Logga in
  2. Gå till "all-postcards"
  3. Klicka på "Delete" för vykortet
  4. Bekräfta alerten
  5. Verifiera att vykortet är borta efter omladdning

### TC1.4 – Återinloggning och validering
- **Referens till krav:** Sessionshantering och datakonsistens efter in-/utloggning
- **Indata:** Inloggning efter radering
- **Utdata:** Raderat vykort är fortsatt borta
- **Teststeg:**
  1. Logga ut
  2. Logga in igen
  3. Gå till "all-postcards"
  4. Verifiera att vykortet är borta

---

## ✅ Testresultat

| Testfall  | Resultat |
|-----------|----------|
| TC1.1     | Godkänt  |
| TC1.2     | Godkänt  |
| TC1.3     | Godkänt  |
| TC1.4     | Godkänt  |

---

## Kommentar

Testningen har fokuserat på krav från Version 1. Funktionerna testade motsvarar användningsfall kring vykortets livscykel: skapa – visa – ta bort – verifiera. Testerna kan enkelt upprepas av oberoende testare med tillgång till webbläsare.

Version 2-funktioner testas ej då de ännu inte är implementerade. Kommande iteration bör inkludera negativ testning och användartester från externa personer.

👉 [URL till Readme](https://github.com/niklasgolf/unique-postcard) Tillbaka till förstasidan  
