# Welcome to the DigitalnoPotrdiloSIGEN-CA wiki!

## O projektu
Projekt predstavlja celostno digitalno platformo za pridobitev kvalificiranih
digitalnih potrdil, ki temelji na zanesljivi identifikaciji na daljavo, naprednem biometričnem
preverjanju obraza, za povečanje varnosti in preprečevanje goljufij, saj sistem potrjuje
prisotnost dejanske osebe. Postopek je optimiziran za mobilne naprave, kar omogoča
izdajo potrdila neposredno v mobilni napravi. Sistem zagotavlja popolnoma avtomatiziran
in varen postopek, skladen z evropsko Uredbo eIDAS, ki omogoča izdajo potrdil 24 ur na
dan, 7 dni v tednu, brez potrebe po fizičnem obisku prijavne službe na upravni enoti. To
zagotavlja izjemno dostopnost in bistveno skrajša čas od vložitve zahteve do uporabe
potrdila. Sistem je zasnova tudi za minimalno število korakov in je prilagodljiv tudi
uporabnikom z manj digitalnimi znanji.

## Vplivi rešitve na uporabnike

- **Preprostejši in hitrejši dostop** – pridobitev digitalnega potrdila v manj kot 30 minutah
- **24/7 razpoložljivost** – storitev je dostopna kadarkoli in ni več omejena na posamezne upravne enote
- **Nižji stroški** – odprava potnih stroškov, nepotrebnega tiskanja papirja in izgube časa
- **Mobilna podpora** – uporaba neposredno na mobilnih napravah
- **Boljša uporabniška izkušnja** – intuitiven uporabniški vmesnik za vse fizične osebe in državljane v tujini

## Vplivi rešitve na ponudnika storitve

- **Hitrejši čas opravljanja** – izdaja digitalnega potrdila v manj kot 30 minutah
- **Znižani stroški in obseg dela** – zmanjšanje fizičnega dela na lokacijah, kar pomeni manjšo potrebo po zaposlenih in nižje stroške plač
- **Znižanje obremenjenosti zaposlenih** – manjša delovna obremenitev zaradi popolne digitalizacije postopkov
- **Zmanjšanje čakalnih vrst na upravnih enotah** – manj ljudi na fizičnih lokacijah

## Aplikacija digitalizira celoten proces:

1. Registracija uporabnika z vgrajenim GDPR consent managementom
2.  Fotografiranje osebne izkaznice z OCR ekstrakcijo podatkov
3.  Biometrična verifikacija (selfie matching)
4.  Plačilo preko varnih plačilnih kanalov
5.  Izdaja certifikata skladno z eIDAS standardi
6.  Varno shranjevanje privatnega ključa na napravi

## Funkcionalnosti:
Trenutno implementirano (v1.0)
 Uporabniški vmesnik - Modern design z DM Sans/Manrope fonts
 Registracija in prijava - JWT avtentikacija
 Multi-step wizard - 5-stopenjski postopek pridobitve certifikata
 GDPR obvestila - Transparentnost obdelave podatkov
 Izjava o zasebnosti - Podrobna dokumentacija GDPR
 Cookie policy - Upravljanje piškotkov
 24/7 Support chat - Floating button za pomoč

## V razvoju (v1.1 - GDPR Nadgradnja)

1. GDPR Consent Management (Issue #1)
> * Granularno soglasje (nujno / analitika / marketing)
> * Dvojni opt-in za email
> * Verzioniranje consent forms

2. Right to be Forgotten (Issue #2)
> * "Izvozi moje podatke" funkcionalnost
> * "Izbriši moj račun" workflow z 30-dnevnim grace periodom
> * Anonimizacija osebnih podatkov

3. Audit Logging (Issue #3)
> * Beleženje vseh dostopov do PII
> * Admin mora navesti razlog za dostop
> * Uporabnik vidi "Zgodovina dostopov"

4. Session Management (Issue #4)
> * 15-minutni inactivity warning
> * 20-minutni avtomatski logout
> * Refresh token pattern

5. Data Breach Workflow (Issue #5)
> * Incident Management admin panel
> * Avtomatska notifikacija IP (72h deadline)
> * Email obvestila prizadetim uporabnikom

6. Cookie Consent Banner (Issue #6)
> * Blocking modal na prvi obisk
> * Conditional loading GA/FB scripts
> * Privacy-friendly analytics (Matomo)

## Načrtovano (v2.0)
* Mobile App - React Native za iOS/Android
*  Face ID/Touch ID - Biometrična prijava
*  Push notifications - Obvestila o poteku certifikata
*  Multi-language - Angleščina, Nemščina, Italijanščina
*  Certificate revocation - Samopostrežno preklicanje
*  API za tretje osebe - Integracija z eUprava sistemi


 ## Milestones & Timeline
M1: GDPR Legal Foundation
Rok: 20. januar 2026
Status: 60% complete
> *  Privacy Policy dokumentacija
> *  Cookie Policy dokumentacija
> *  Consent Management (Issue #1)
> *  Right to be Forgotten (Issue #2)
> *  Cookie Consent Banner (Issue #6)

M2: GDPR Security & Monitoring
Rok: 27. januar 2026
Status: 30% complete
> *  Audit Logging sistem (Issue #3)
> *  Session timeout implementation (Issue #4)
> *  Encryption at rest
> *  Penetration testing

M3: GDPR Incident Response
Rok: 3. februar 2026
Status: Not started
> *  Data Breach Notification workflow (Issue #5)
> *  Incident Response Plan dokumentacija
> *  DPO dashboard
> *  Quarterly drill testing

M4: GDPR Continuous Compliance
Rok: 10. februar 2026
Status: Not started
> *  Automated DPIA (Data Protection Impact Assessment)
> *  Compliance monitoring dashboard
> *  Annual GDPR audit preparation
> *  Staff training materials
