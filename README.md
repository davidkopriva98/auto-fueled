<p align="right">
  <strong>🇸🇮 Slovenščina</strong> &nbsp;|&nbsp; <a href="README.en.md">🇬🇧 English</a>
</p>

<div align="center">
  <img src="docs/assets/logo.png" alt="Logotip AutoFueled" width="96" height="96" />
  <h1>AutoFueled</h1>
  <p><strong>Vaša samostojno gostovana platforma za sledenje porabe goriva, vzdrževanja, stroškov in poti vozil.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Angular-21-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular 21" />
    <img src="https://img.shields.io/badge/Spring%20Boot-4.2-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot 4.2" />
    <img src="https://img.shields.io/badge/Java-25-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 25" />
    <img src="https://img.shields.io/badge/PostgreSQL-18-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 18" />
    <img src="https://img.shields.io/badge/OpenLayers-8-1F6B75?style=flat-square&logo=openlayers&logoColor=white" alt="OpenLayers" />
    <img src="https://img.shields.io/badge/Chart.js-4-FF6384?style=flat-square&logo=chartdotjs&logoColor=white" alt="Chart.js" />
    <img src="https://img.shields.io/badge/Gemini-OCR-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini OCR" />
    <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
    <img src="https://img.shields.io/badge/PWA-Ready-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA Ready" />
  </p>

  <p>
    <a href="#-zakaj-autofueled">Pregled</a> ·
    <a href="#-pregled-funkcionalnosti">Funkcionalnosti</a> ·
    <a href="#-tehnični-poudarki">Tehnični poudarki</a> ·
    <a href="#-arhitektura">Arhitektura</a> ·
    <a href="#-struktura-repozitorija">Struktura</a> ·
    <a href="#-začetek-uporabe">Začetek uporabe</a>
  </p>
</div>

<br />

<p align="center">
  <img src="docs/screenshots/hero-analytics.png" alt="Nadzorna plošča statistike vozila AutoFueled" width="100%" />
</p>

---

## ✨ Zakaj AutoFueled?

Večina aplikacij za sledenje porabi goriva zaklene vaše podatke za naročninami, nadležnimi oglasi ali okornimi preglednicami. **AutoFueled** je **samostojno gostovana, zasebnosti prijazna spletna aplikacija in PWA**, zasnovana tako, da vam daje popoln nadzor nad vsakim kilometrom, računom, servisnim zapisom in kompletom pnevmatik v vaši osebni ali družinski garaži.

Fotografirajte račun za gorivo in pustite, da **Gemini AI OCR** samodejno izpolni podatke o tankanju. Poglobite se v dejanski vpliv vožnje — preverite, kako zimske gume, strešni kovček, avtocesta ali mestni zastoji vplivajo na vašo porabo. Spremljajte dejanske **stroške lastništva (TCO)**, oglejte si vsako evropsko tankanje na interaktivnih zemljevidih in stara vozila z enim klikom premaknite v urejen arhiv samo za branje, ne da bi izgubili en sam zapis.

---

## 📸 Pregled funkcionalnosti

### 1. Garaža in življenjski cikel vozil

Upravljajte več vozil hkrati z ostrimi sličicami WebP, optimiziranimi prek `imgproxy`, označevanjem priljubljenih vozil in odzivnim zložljivim stranskim menijem Material 3. Ko vozilo prodate ali upokojite, ga z enim klikom arhivirajte — njegova celotna zgodovina ostane ohranjena v **načinu samo za branje**, aktivna garaža pa ostane pregledna.

<p align="center">
  <img src="docs/screenshots/garage-vehicles.png" alt="Pregled garaže in aktivnih vozil v AutoFueled" width="100%" />
</p>

- Nadzorna plošča z več vozili in hitrim preklapljanjem med aktivnimi in arhiviranimi vozili (*Vozila* `/vehicle` in *Arhivirana vozila* `/archived`)
- Kontekstna dejanja v stranskem meniju za dodajanje, urejanje, arhiviranje ali ponovno aktiviranje izbranega vozila
- Način samo za branje za arhivirana vozila na vseh pogledih: gorivo, stroški, gume, nastavitve barv porabe in priložene datoteke
- Neblokirajoč zagon z vgrajenim začetnim zaslonom in brezconskim (*zoneless*) upodabljanjem v Angular 21

---

### 2. Sledenje gorivu in AI OCR računov

Zabeležite **polna** in **delna** tankanja v nekaj sekundah — ali pa se ročnemu vnosu povsem izognite s skeniranjem fotografije računa. Barvne oznake resnosti takoj pokažejo varčna in potratna tankanja, neposredna integracija s storitvijo **Goriva.si** pa olajša iskanje lokalnih cen goriv v Sloveniji.

<p align="center">
  <img src="docs/screenshots/fuel-log.png" alt="Dnevnik porabe goriva z barvnimi oznakami" width="100%" />
  <br /><sub><b>Dnevnik porabe</b> — Polna in delna tankanja z barvnimi oznakami in razdelitvijo vrst cest</sub>
</p>

- **Skeniranje računov z Gemini AI OCR** (`POST /api/receipt/parse`) s pomanjšanjem slike na strani odjemalca in strukturiranim zajemom litrov, cene na liter, skupnega zneska, datuma, bencinske postaje in geokodiranega mesta
- Začasno shranjevanje računov v **MinIO/Silo S3** s samodejnim 7-dnevnim brisanjem prek pravil življenjskega cikla
- Prilagodljivi **pragovi in barve porabe** za vsako vozilo posebej
- Samodejno preračunavanje vmesnih delnih tankanj ob zaključku polnega rezervoarja
- Pametna lokacija GPS in povratno geokodiranje Nominatim s slovenskimi cenami goriv prek **Goriva.si**

---

### 3. Statistika vozila in nadzorna plošča TCO

Spoznajte svoje vozilo precej globlje od enega samega povprečja. Vse statistike lahko filtrirate po obdobjih **Vse**, **Zadnjih 12 mes.** ali posameznih **letih** s predpomnjeno agregacijo na strežniku in takojšnjim osveževanjem.

- **Ključni kazalniki (KPI)**: Utežena povprečna poraba (z razliko zadnjih 5 tankanj), prevoženi kilometri in mesečni tempo, strošek na km (`€/km`) ter število polnih in vseh postankov
- **Rekordi porabe**: Mediana, najnižja in najvišja poraba, najdaljši doseg ter povprečno število km na tank — vsak zapis vodi neposredno do ustreznega tankanja
- **Stroški lastništva (TCO)**: Skupni strošek na 100 km, delež goriva, mesečno/letno povprečje in interaktivni **Chart.js krofni grafikon** po kategorijah stroškov
- **Najpogostejše črpalke in cene goriva**: Skupna količina natočenega goriva, povprečna/najnižja/najvišja cena na liter ter krofni grafikon obiska črpalk
- **Vpliv vožnje in sezon**: Razdelitev cest (**Mesto / Primestna / Avtocesta**), način vožnje (**Eko / Normalna / Dinamična**), vpliv strešnega kovčka in zastojev ter primerjava **Zima (nov–mar)** in **Poletje (apr–okt)**
- **Aktivnost in gume**: Ocenjeni letni kilometri, povprečno dni med tankanji in montirani kompleti pnevmatik z aktualno prevoženo razdaljo

<p align="center">
  <img src="docs/screenshots/analytics-europe-map.png" alt="Zemljevid držav tankanja po Evropi" width="100%" />
  <br /><sub><b>Države tankanja</b> — Interaktivni koropletni zemljevid Chart.js Geo z državami, v katerih ste tankali</sub>
</p>

---

### 4. Interaktivni grafi in zemljevidi

Spremljajte trende skozi čas ter si oglejte tako vse lokacije tankanj kot tudi vaše najpogostejše poti.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/charts-trends.png" alt="Povečljivi grafi porabe in cen goriva" width="100%" />
      <br /><sub><b>Grafi trendov</b> — Povečljiva zgodovina porabe in cen goriva</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/maps-routes.png" alt="Zemljevid OpenLayers in shranjene poti GraphHopper" width="100%" />
      <br /><sub><b>Zemljevidi in shranjene poti</b> — OpenLayers z razdelitvijo cest po tipih</sub>
    </td>
  </tr>
</table>

- **Povečljivi grafi Chart.js** za spremljanje porabe in cen goriva, ločeni z lenim nalaganjem `@defer`
- **Interaktivni zemljevidi OpenLayers** z vsemi postanki za tankanje in **Nginx predpomnjenimi ploščicami OpenStreetMap**
- **Shranjene poti (GraphHopper)** s samodejnim izračunom razdalj po tipu ceste (Mesto / Primestna / Avtocesta) in hitrim povezovanjem na vnose porabe

---

### 5. Stroški, servisna zgodovina in upravljanje pnevmatik

Poleg goriva vodite popoln in pregleden dnevnik stroškov lastništva, servisnih posegov, dokumentov in sezonskih menjav pnevmatik.

<p align="center">
  <img src="docs/screenshots/costs-tyres.png" alt="Stroški vozila, servisni zapisi in pnevmatike" width="100%" />
</p>

- **Kategorizirani stroški in servisi** s prilagodljivimi *Kategorijami stroškov* in prilogami v **MinIO/Silo S3** (računi, potrdila, fotografije)
- **Evidenca pnevmatik in menjav** s sledenjem znamke, dimenzij, sezone, datuma menjave, stanja števca in prevoženih kilometrov za vsak komplet
- **Imenik bencinskih postaj** (*Bencinske postaje*) z logotipi ponudnikov, lokacijo na zemljevidu in hitro ponovno uporabo

---

### 6. Mobilna PWA izkušnja

Zasnovana za uporabo na bencinski črpalki prav tako kot na namizju. Namestite AutoFueled neposredno na domači zaslon za hitro, aplikaciji podobno izkušnjo na iOS in Android — z **brezconskim Angular 21**, **Angular Service Workerjem** in vgrajenim začetnim zaslonom.

<p align="center">
  <img src="docs/screenshots/mobile-fuel.png" alt="Mobilni pogled dnevnika porabe AutoFueled" width="280" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/screenshots/mobile-analytics.png" alt="Mobilni pogled statistike vozila AutoFueled" width="280" />
</p>

- Namestljiva **progresivna spletna aplikacija (PWA)** z odzivnim mobilnim menijem in hitrimi plavajočimi gumbi (FAB)
- Leno nalaganje modulov po poteh in bloki `@defer` za zemljevide in grafe za hiter zagon tudi na mobilnih omrežjih
- Nežne sezonske zimske animacije na platnu (utripajoče lučke in sneženje z upoštevanjem nastavitve `prefers-reduced-motion`)

---

## 🛠️ Tehnični poudarki

- **Zmogljivost čelnega dela (Frontend)**: Selitev na **brezconski (*zoneless*) Angular 21**, selektivno prednalaganje poti, `@defer` leno nalaganje za OpenLayers in Chart.js, protočno pretvarjanje slik v WebP prek `imgproxy` ter optimizacije Lighthouse z neblokirajočim zagonom.
- **Zajem računov z AI OCR**: Integracija **Google Gemini** s strukturiranim JSON izhodom, zmanjševanjem slik na strani odjemalca prek `<canvas>`, geokodiranjem mest (Nominatim) in samodejnim 7-dnevnim brisanjem začasnih slik v S3.
- **Zaledna analitika in predpomnjenje**: **Java 25 / Spring Boot 4.2** agregirani API za statistiko vozila s filtriranjem po obdobjih, predpomnjenjem Spring Cache z namenskim razveljavljanjem ob spremembah ter 35 verzioniranimi migracijami **Flyway**.
- **Predpomnjenje in varnost prek posrednika**: **Nginx** predpomni slike WebP in ploščice OpenStreetMap (skladno s pravili poštene uporabe), medtem ko produkcijo ščiti brezstanjska predavtentikacija **Authelia** (`Remote-User`).
- **Avtomatiziran CI/CD (CalVer)**: Delovni tokovi GitHub Actions za samodejne izdaje v obliki `YYYY.M.MICRO`, objavo slik Docker v GHCR in čiščenje starih različic.

---

## 🏗️ Arhitektura

AutoFueled deluje kot samostojen sklad Docker Compose za povratnim posrednikom Nginx, ki združuje hitro predpomnjenje statičnih datotek in slik z brezstanjsko predavtentikacijo SSO.

```mermaid
flowchart TD
    User[Brskalnik in mobilna PWA] --> Authelia[Authelia SSO]
    Authelia --> Nginx[Nginx povratni posrednik]

    subgraph Stack[Docker Compose sklad]
        Nginx -->|SPA in datoteke| UI[Angular 21 UI]
        Nginx -->|REST API| API[Spring Boot 4.2 API]
        Nginx -->|Predpomnjene slike| Imgproxy[imgproxy WebP]
        API --> DB[(PostgreSQL 18)]
        API --> MinIO[(MinIO Silo S3)]
        Imgproxy --> MinIO
    end

    subgraph External[Zunanje integracije]
        Nginx -->|Predpomnjene ploscice| OSM[OpenStreetMap]
        API --> Gemini[Google Gemini OCR]
        API --> GH[GraphHopper usmerjanje]
        API --> Nominatim[Nominatim geokodiranje]
        API --> Goriva[Goriva.si cene goriv]
    end
```

- **Predpomnjenje in zmogljivost**: Nginx predpomni tako pomanjšane slike WebP iz `imgproxy` kot tudi posredovane ploščice OpenStreetMap (z ustreznim `User-Agent` v skladu s pogoji poštene uporabe), medtem ko lupina Angular `index.html` ostane nepredpomnjena za zanesljivo posodabljanje novih izdaj.
- **Varnost**: Produkcijske končne točke ščiti **Authelia** forward auth, ki posreduje prijavljenega uporabnika prek glave `Remote-User` (za lokalni razvoj je na voljo `SECURITY_SKIP_PREAUTH=true`).
- **Razvoj podatkovne sheme**: Migracije baze podatkov so verzionirane in se samodejno izvajajo s **Flyway**.

---

## 📁 Struktura repozitorija

Ta krovni repozitorij povezuje tri repozitorije AutoFueled kot **Git podmodule** (ki sledijo veji `master`) z imeni map, ki ohranjajo relativne poti za gradnjo slik Docker Compose:

| Podmodul | Tehnologije | Veja | Odgovornost |
| :--- | :--- | :--- | :--- |
| [`auto-fueled-ui`](auto-fueled-ui) | Angular 21 (zoneless), Angular Material 3, OpenLayers, Chart.js, Vitest, PWA | `master` | Odziven slovenski spletni vmesnik, odjemalec za skeniranje računov, interaktivni grafi/zemljevidi in service worker |
| [`auto-fueled-service`](auto-fueled-service) | Spring Boot 4.2, Java 25, Spring Security, PostgreSQL 18, Flyway, MinIO SDK, OkHttp, Gson, Apache Tika | `master` | REST API, statistika vozil in predpomnjenje, Gemini OCR, usmerjanje GraphHopper ter integraciji Nominatim in Goriva.si |
| [`auto-fueled-infra`](auto-fueled-infra) *(Zasebno)* | Docker Compose, Nginx 1.31, PostgreSQL 18, MinIO/Silo, imgproxy, skripte PowerShell/Bash | `master` | Razvojni/produkcijski skladi Compose, nastavitve predpomnjenja Nginx, varnostno kopiranje/obnova in migracijske skripte *(ostaja zasebno za osebno konfiguracijo strežnika)* |

---

## 🚀 Začetek uporabe

### Predpogoji

- **Git** (s podporo za podmodule)
- **Docker & Docker Compose** (za zagon celotnega sklada)
- **Node.js 24+** in **JDK 25 / Maven 3.x** (neobvezno, za lokalni razvoj UI/API)

### 1. Kloniranje s podmoduli

```bash
git clone --recurse-submodules https://github.com/davidkopriva98/auto-fueled.git
cd auto-fueled
```

Če ste repozitorij že klonirali brez zastavice `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

### 2. Nastavitev okoljskih spremenljivk

> **Opomba:** Podmodul `auto-fueled-infra` je **zaseben** (vsebuje osebne nastavitve domačega strežnika). Javni obiskovalci lahko neposredno pregledujejo celotno kodo v `auto-fueled-ui` in `auto-fueled-service`.

Za celoten sklad Docker Compose ustvarite datoteko `.env` z naslednjimi spremenljivkami: `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`, `MINIO_BUCKET`, `GRAPH_HOPPER_KEY`, `APP_PUBLIC_URL`, ter neobvezno `GEMINI_API_KEY` in `GEMINI_MODEL`.

> **Namig:** Če pustite `GEMINI_API_KEY` prazen, se zaledni del še vedno normalno zažene; končna točka za OCR računov do nastavitve ključa vrača `503 Service Unavailable`.

### 3. Zagon sklada

- **Razvojni sklad** (`auto-fueled-infra/dev/docker-compose.yml`):
  ```bash
  docker compose -f auto-fueled-infra/dev/docker-compose.yml up -d
  ```
- **Produkcijski sklad** (`auto-fueled-infra/prod/docker-compose.yml`):
  ```bash
  docker compose -f auto-fueled-infra/prod/docker-compose.yml up -d
  ```

Za navodila lokalnega zagona posameznih storitev si oglejte [`auto-fueled-ui/README.md`](auto-fueled-ui/README.md) in [`auto-fueled-service/README.md`](auto-fueled-service/README.md).

### 4. Posodabljanje podmodulov

```bash
git submodule update --remote --merge
```

---

## 🏷️ Izdaje in verzioniranje

Tako `auto-fueled-ui` kot `auto-fueled-service` uporabljata samodejno **koledarsko verzioniranje (CalVer)** v obliki `YYYY.M.MICRO` prek GitHub Actions:

- Združitev PR v vejo `development` samodejno izvede rebase na vejo `master`.
- Zagon delovnega toka **CalVer Release and Docker Build** poveča verzijo (z neobvezno ročno preglasitvijo `custom_version`), zgradi in potisne slike Docker v **GitHub Container Registry (GHCR)**, ustvari izdajo GitHub Release z opombami in počisti stare oznake slik.

---

<div align="center">
  <sub>Vse pravice pridržane · Objavljeno izključno za ogled portfelja — glejte <a href="LICENSE">LICENSE</a></sub>
</div>
