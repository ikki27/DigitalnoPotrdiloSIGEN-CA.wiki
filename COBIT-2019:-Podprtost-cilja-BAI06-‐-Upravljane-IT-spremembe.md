## 1) Katere prakse BAI06 so podprte z GitHubom in v kolikšni meri?

### BAI06.01 – Evaluate, prioritize and authorize change requests
**Podpora: visoka**, nekaj delov je procesnih/izven GitHuba.

**GitHub mehanizmi:**
- **Formalne zahteve za spremembo:** Pull Request + PR template, Issue + Issue template.
- **Kategorizacija sprememb:** Labels, Milestones, GitHub Projects (polja/atributi).
- **Prioritizacija:** Labels (npr. P1/P2), Projects pogledi/sort, Milestones.
- **Formalna odobritev:** Required reviews, CODEOWNERS, Branch protection, Required status checks.
- **Planiranje/terminiranje:** Milestones, Projects (roadmap), Releases/Release notes. Delno, saj npr. ni klasičnega ITSM koledarskega planiranja.
- **Ocena vplivov/rizikov:** Checklist v PR templatu, Security/Code scanning, CI/CD “gates”.
- **Vpliv zunanjih izvajalcev/SLA:** GitHub lahko dokumentira in povezuje dokazila, ne upravlja pa pogodb/SLA. Pri tem je bolj delno/zunaj

GitHub zelo dobro omogoča dele kot je npr. vodenje zahteve za spremembo od prijave, pregleda in odobritve do izvedbe in zaključka spremembe, slabše pa dele, ki so tipično ITSM/CMDB/pogodbeni, kot imajo to npr. Jira Service Management. GitHub Issues služijo kot formalne zahteve za spremembo. Labels (oznake) omogočajo kategorizacijo (npr. bug, feature, infrastructure). Pull Requests (PR) pa so ključni za ocenjevanje vpliva in avtorizacijo (pregled kode s strani sodelavcev in končna odobritev pred združitvijo).

---

### BAI06.02 – Manage emergency changes
**Podpora: srednja**, močno odvisna od dogovorjenega procesa v ekipi.

**GitHub mehanizmi:**
- **Definicija “emergency change”:** dokumentacija (README/Wiki), pravila poimenovanja, labels.
- **Postopek razglasitve/odobritve/beleženja:** PR + posebna pravila (label “hotfix/emergency”, posebna veja), GitHub Actions workflow.
- **Nujni dostopi (odobritev, dokumentiranje, preklic):** GitHub roles/permissions; (na višjih planih) audit log. Časovno omejeni dostopi in preklic so praviloma ročni.
- **Spremljanje in post-implementation review (PIR):** PR/Issue zgodovina, naloge za PIR, Actions/deploy evidence.

GitHub pomaga slediti in dokazovati, kaj se je zgodilo, ne more pa sam zagotoviti pravilne izvedbe nujnega postopka brez dogovora/discipline. GitHub omogoča hitro kreiranje vej (branches) za nujne popravke (hotfixes). Postopek odobritve po spremembi pa se mora izvajati procesno (npr. s posebnimi oznakami "emergency" na PR-ih), vendar GitHub ne "ve" samodejno, kaj je nujna sprememba, če to ni vnaprej definirano v pravilih repozitorija.

---

### BAI06.03 – Track and report change status
**Podpora: zelo visoka**.

**GitHub mehanizmi:**
- **Funkcionalnost GitHub Projects:** (Kanban table) samodejno vizualizira stanje sprememb (v čakalni vrsti, v delu, zaključeno).
- **Statusi sprememb:** open/closed/merged (Issues/PR), stanje review-a, CI status checks.
- **Audit trail:** timeline, commiti, komentarji, approvals.
- **Spremljanje odprtih sprememb:** query/filters, notifications, Projects.
- **Poročanje:** osnovno v UI + zelo dobro prek API/Exports.

To je ena najmočnejših točk GitHuba. Funkcionalnost GitHub Projects (Kanban table) samodejno vizualizira stanje sprememb (v čakalni vrsti, v delu, zaključeno). Vsak PR in Issue ima vnaprej določeno stanje (Open/Closed/Merged), kar omogoča popolno sledljivost od ideje do implementacije.

---

### BAI06.04 – Close and document the changes
**Podpora: visoka.**

**GitHub mehanizmi, ki podpirajo prakso:**
- **Posodobitev dokumentacije ob spremembi:** dokumentacija v repozitoriju, PR zahteva docs spremembe, “docs check” v CI.
- **Retention obdobje dokumentacije:** GitHub zgodovino hrani, “politika hrambe” je stvar organizacije/compliance. To je bolj delno, saj ne omogoča nativnega določanja, uveljavljanja ali samodejnega nadzora nad politiko hrambe dokumentacije. Zato je dejansko retention obdobje odvisno od internih pravil organizacije in skladnosti
- **Dokumentacija pod istim nivojem review-a kot sprememba:** isti PR review/approval “gates”.

GitHub to podpira zelo dobro, če ekipa uvede pravilo “no merge without docs”. Samodejno beleži zgodovino vseh sprememb. Ko se PR združi (merge), se lahko povezani Issue samodejno zapre. Dokumentacija (npr. datoteke README, Wiki ali Markdown dokumentacija znotraj kode) se posodablja v istem delovnem toku kot koda.

---
## 2) Katere metrike cilja BAI06 GitHub podpira samodejno?

GitHub omogoča samodejno ali delno spremljanje nekaterih metrik cilja BAI06, predvsem tam, kjer so spremembe vodene prek Issues in Pull Requestov ter so ustrezno označene.

### Samodejno podprte metrike

- **Število in starost odprtih zahtevkov za spremembe (BAI06.03a)**  
  GitHub samodejno beleži stanje zahtevkov (odprto, zaprto), čas njihovega nastanka in zadnjo aktivnost. Na podlagi teh podatkov je mogoče neposredno spremljati, koliko zahtevkov čaka v vrsti in kako dolgo so odprti.

### Delno podprte metrike

- **Delež sprememb, ki so obravnavane kot nujne (BAI06.02b)**  
  GitHub omogoča štetje nujnih sprememb, če so te dosledno označene (npr. z oznako *emergency* ali *hotfix*). Samodejno spremljanje je mogoče le, če ekipa dosledno uporablja dogovorjene oznake.

- **Delež zahtevkov za spremembe, o katerih so deležniki pravočasno obveščeni (BAI06.03b)**  
  GitHub samodejno pošilja obvestila o spremembah in vodi časovno sled aktivnosti, vendar je ocena pravočasnosti odvisna od vnaprej določenih pravil ali časovnih mej.

- **Delež pravočasno posodobljene uporabniške in procesne dokumentacije (BAI06.04b)**  
  GitHub beleži čas sprememb in zgodovino dokumentacije. Za spremljanje pravočasnosti je potrebno povezati spremembe kode z ustreznimi posodobitvami dokumentacije in določiti časovne kriterije.
