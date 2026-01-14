## 1) Katere prakse BAI06 so podprte z GitHubom in v kolikšni meri?

### BAI06.01 – Evaluate, prioritize and authorize change requests
**Podpora na GitHubu: visoka** (večinoma nativno), nekaj delov je procesnih/izven GitHuba.

**GitHub mehanizmi, ki podpirajo prakso:**
- **Formalne zahteve za spremembo:** Pull Request (PR) + PR template, Issue + Issue template ✅
- **Kategorizacija sprememb:** Labels, Milestones, GitHub Projects (polja/atributi) ✅
- **Prioritizacija:** Labels (npr. P1/P2), Projects pogledi/sort, Milestones ✅ *(delno – odvisno od dogovorjenih pravil)*
- **Formalna odobritev:** Required reviews, CODEOWNERS, Branch protection, Required status checks ✅✅
- **Planiranje/terminiranje:** Milestones, Projects (roadmap), Releases/Release notes ✅ *(delno – ni klasičnega ITSM koledarskega planiranja)*
- **Ocena vplivov/rizikov:** Checklist v PR templatu, Security/Code scanning, CI/CD “gates” ✅ *(vsebina ocene je še vedno odgovornost ekipe)*
- **Vpliv zunanjih izvajalcev/SLA:** GitHub lahko dokumentira in povezuje dokazila, ne upravlja pa pogodb/SLA ⚠️ *(delno/zunaj)*

**Sklep:** GitHub zelo dobro pokrije tok “change request” (log → review → approval → merge), slabše pa dele, ki so tipično ITSM/CMDB/pogodbeni.

---

### BAI06.02 – Manage emergency changes
**Podpora: srednja** (močno odvisna od dogovorjenega procesa v ekipi).

**GitHub mehanizmi, ki podpirajo prakso:**
- **Definicija “emergency change”:** dokumentacija (README/Wiki), pravila poimenovanja, labels ✅ *(procesno)*
- **Postopek razglasitve/odobritve/beleženja:** PR + posebna pravila (label “hotfix/emergency”, posebna veja), GitHub Actions workflow ✅ *(delno)*
- **Nujni dostopi (odobritev, dokumentiranje, preklic):** GitHub roles/permissions; (na višjih planih) audit log. Časovno omejeni dostopi in preklic so praviloma ročni ⚠️
- **Spremljanje in post-implementation review (PIR):** PR/Issue zgodovina, naloge za PIR, Actions/deploy evidence ✅✅ *(PIR vsebina je proces)*

**Sklep:** GitHub pomaga slediti in dokazovati, kaj se je zgodilo, ne more pa sam zagotoviti pravilne izvedbe nujnega postopka brez dogovora/discipline.

---

### BAI06.03 – Track and report change status
**Podpora: zelo visoka** (nativno).

**GitHub mehanizmi, ki podpirajo prakso:**
- **Statusi sprememb:** open/closed/merged (Issues/PR), stanje review-a, CI status checks ✅✅
- **Audit trail:** timeline, commiti, komentarji, approvals ✅✅
- **Spremljanje odprtih sprememb:** query/filters, notifications, Projects ✅✅
- **Poročanje:** osnovno v UI + zelo dobro prek API/Exports ✅✅

**Sklep:** To je ena najmočnejših točk GitHuba.

---

### BAI06.04 – Close and document the changes
**Podpora: visoka.**

**GitHub mehanizmi, ki podpirajo prakso:**
- **Posodobitev dokumentacije ob spremembi:** dokumentacija v repozitoriju, PR zahteva docs spremembe, “docs check” v CI ✅✅
- **Retention obdobje dokumentacije:** GitHub zgodovino hrani, “politika hrambe” je stvar organizacije/compliance ⚠️ *(delno)*
- **Dokumentacija pod istim nivojem review-a kot sprememba:** isti PR review/approval “gates” ✅✅

**Sklep:** GitHub to podpira zelo dobro, če ekipa uvede pravilo “no merge without docs”.

---

## 2) Katere metrike cilja BAI06 so na GitHubu podprte samodejno?

Spodaj so COBIT “Example Metrics” in ocena, ali GitHub metriko podpira samodejno.

### BAI06.01 – Example Metrics
- **a. Amount of rework caused by failed changes** → ❌ ni samodejno  
  GitHub ne pozna pojma “rework” brez dodatnih pravil/oznak ali zunanje analitike (npr. revert commiti, dodatni PR-ji, failed deployments).
- **b. Percent of unsuccessful changes due to inadequate impact assessments** → ❌ ni samodejno  
  Vzrok (“inadequate impact assessment”) je presoja ljudi/procesa.

---

### BAI06.02 – Example Metrics
- **a. Number of emergency changes not authorized after the incident** → ❌ ni samodejno  
  Zahteva jasno definicijo “emergency” in dokaz “after-the-fact authorization”.
- **b. Percent of total changes that are emergency fixes** → ⚠️ delno  
  GitHub lahko šteje spremembe, če so nujne spremembe dosledno označene (label/branch/PR template). Samo označevanje ni avtomatsko.

---

### BAI06.03 – Example Metrics
- **a. Number and age of backlogged change requests** → ✅ podprto samodejno  
  GitHub ima za Issues/PR status (open), čas kreiranja in aktivnost → backlog in starost je mogoče izračunati iz sistema (UI filtri ali API).
- **b. Percent of change request status reported to stakeholders in a timely manner** → ⚠️ delno  
  GitHub pošilja notifikacije in vodi timeline, vendar “pravočasno” zahteva definiran SLA in merilno logiko (pogosto prek API/izvozov).

---

### BAI06.04 – Example Metrics
- **a. Number of review errors found in the documentation** → ❌ ni samodejno  
  GitHub ima review komentarje, vendar ne zna sam ločiti “review error” v dokumentaciji brez dodatne klasifikacije.
- **b. Percent of user documentation and procedures updates performed in a timely manner** → ⚠️ delno  
  GitHub ima čase merge-a in zgodovino, “pravočasno” pa zahteva pravila (npr. povezava PR ↔ docs sprememba + prag).

---
