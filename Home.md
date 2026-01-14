# Welcome to the DigitalnoPotrdiloSIGEN-CA wiki!

## O projektu
Digitalizacija Digitalnega Potrdila je inovativna mobilna aplikacija, ki omogoča slovenskim državljanom hitro in varno pridobitev kvalificiranega digitalnega potrdila SIGEN-CA neposredno preko mobilne naprave.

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


## GDPR & Varnost
Projekt je v fazi GDPR nadgradnje z namenom doseči 100% skladnost z EU uredbo:
![gdpr](https://github.com/user-attachments/assets/f96cec56-e45a-47a9-abf2-1220953bd657)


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
