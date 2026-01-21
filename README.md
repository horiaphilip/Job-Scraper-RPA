# 🤖 Job Scraper


> **Soluție RPA enterprise-grade pentru extragerea automată a ofertelor de muncă de pe multiple platforme românești de recrutare, cu analiză AI și raportare automată prin email.**

---

## 📋 Cuprins

- [Prezentare Generală](#-prezentare-generală)
- [Caracteristici](#-caracteristici)
- [Structura Proiectului](#-structura-proiectului)
- [Cerințe de Sistem](#-cerințe-de-sistem)
- [Instalare și Configurare](#-instalare-și-configurare)
- [Utilizare](#-utilizare)
- [Componente Detaliate](#-componente-detaliate)
- [Configurare Avansată](#-configurare-avansată)
- [Tratarea Erorilor](#-tratarea-erorilor)


---

## 🎯 Prezentare Generală

**Job Scraper** este o soluție de automatizare robotică construită pe template-ul **REFramework** de la UiPath. Proiectul automatizează procesul de căutare și agregare a ofertelor de muncă de pe cele mai populare platforme de recrutare din România:

- **[BestJobs.ro](https://www.bestjobs.ro)**
- **[eJobs.ro](https://www.ejobs.ro)**

Sistemul extrage datele, le consolidează, aplică analiză bazată pe inteligență artificială și trimite rapoarte detaliate prin email.

### Cazuri de Utilizare

| Scenariu | Descriere |
|----------|-----------|
| **Căutare Automată** | Cautarea joburilor pe piața muncii pentru anumite cuvinte cheie |
| **Agregare Multi-Sursă** | Colectare centralizată din mai multe platforme |
| **Analiză AI** | Evaluare inteligentă a oportunităților de angajare |
| **Raportare Automată** | Notificări și rapoarte periodice prin email |
| **Procesare în Lot** | Gestionarea multiplelor căutări prin Orchestrator Queue |

---

## ✨ Caracteristici

### Funcționalități Principale

- ✅ **Scraping Multi-Platformă** - Extrage date simultan din BestJobs și eJobs
- ✅ **Filtrare Avansată** - Filtrare după keyword, locație, nivel de experiență, tip job
- ✅ **Analiză AI** - Procesare inteligentă a rezultatelor cu generare de rapoarte
- ✅ **Integrare Email** - Trimitere automată prin Gmail cu atașamente
- ✅ **Orchestrator Ready** - Integrare completă cu UiPath Orchestrator Queue
- ✅ **Error Handling Robust** - Tratare comprehensivă a excepțiilor
- ✅ **Screenshot pe Erori** - Captură automată pentru debugging
- ✅ **Mecanism de Retry** - Reîncercare automată pentru tranzacții eșuate
- ✅ **Configurare Externă** - Toate setările în Config.xlsx
- ✅ **Test Framework** - Suite de teste unitare incluse
- ✅ **Logging Avansat** - Jurnalizare detaliată a tuturor operațiunilor

### Tehnologii Utilizate

| Componentă | Tehnologie |
|------------|------------|
| Platform | UiPath Studio 26.0.182.0 |
| Template | REFramework (Robotic Enterprise Framework) |
| Email | Gmail (UiPath GSuite Activities) |
| AI | UiPath Integration Service |
| Web Scraping | UiPath UIAutomation Activities |
| Data | Excel, DataTable |

---


## 📁 Structura Proiectului

```
Job-Scraper-RPA/
│
├── 📄 Main.xaml                           # Entry point principal (State Machine)
├── 📄 project.json                        # Configurare proiect UiPath
├── 📄 entry-points.json                   # Definiții puncte de intrare
├── 📄 LICENSE                             # Licență MIT
├── 📄 README.md                           # Documentație (acest fișier)
│
├── 📁 Framework/                          # Core REFramework Workflows
│   ├── InitAllSettings.xaml              # Încărcare configurație din Config.xlsx
│   ├── InitAllApplications.xaml          # Inițializare aplicații
│   ├── GetTransactionData.xaml           # Extragere date din Queue
│   ├── Process.xaml                      # Orchestrare procesare tranzacție
│   ├── SetTransactionStatus.xaml         # Actualizare status tranzacție
│   ├── RetryCurrentTransaction.xaml      # Logică de reîncercare
│   ├── CloseAllApplications.xaml         # Închidere aplicații
│   ├── KillAllProcesses.xaml             # Terminare procese forțată
│   └── TakeScreenshot.xaml               # Captură ecran pe excepții
│
├── 📁 Business/                           # Logică Business Specifică
│   ├── Process_Keyword.xaml              # Orchestrator principal căutare job
│   ├── Scrape_eJobs.xaml                 # Scraper pentru eJobs.ro
│   ├── Scrape_BestJobs.xaml              # Scraper pentru BestJobs.ro
│   ├── AI.xaml                           # Analiză AI și generare raport
│   └── SendEmail.xaml                    # Trimitere email prin Gmail
│
├── 📁 Data/                               # Date și Configurare
│   ├── Config.xlsx                       # Fișier configurare principal
│   ├── 📁 Input/                         # Date de intrare
│   ├── 📁 Output/                        # Rezultate și rapoarte
│   └── 📁 Temp/                          # Fișiere temporare
│
├── 📁 Tests/                              # Suite de Teste Unitare
│   ├── MainTestCase.xaml                 # Test flux complet
│   ├── InitAllSettingsTestCase.xaml      # Test inițializare setări
│   ├── InitAllApplicationsTestCase.xaml  # Test inițializare aplicații
│   ├── GetTransactionDataTestCase.xaml   # Test extragere date
│   ├── ProcessTestCase.xaml              # Test procesare business
│   └── WorkflowTestCaseTemplate.xaml     # Template pentru teste noi
│
├── 📁 Documentation/                      # Documentație Utilizator
│   └── REFramework Documentation-EN.pdf  # Documentație REFramework
│
├── 📁 Exceptions_Screenshots/             # Capturi ecran pentru debug
│
└── 📁 .settings/                          # Setări UiPath Studio
    ├── Debug/
    └── Release/
```

---

## 💻 Cerințe de Sistem

### Software Obligatoriu

| Componentă | Versiune Minimă | Recomandat |
|------------|-----------------|------------|
| UiPath Studio | 26.0.x | 26.0.182.0+ |
| UiPath Robot | 26.0.x | Ultima versiune |
| Windows | 10/11 | Windows 11 |
| Browser | Chrome/Edge |  

### Pachete UiPath Necesare

```json
{
  "UiPath.Excel.Activities": "3.3.1",
  "UiPath.GSuite.Activities": "3.5.11",
  "UiPath.IntegrationService.Activities": "1.22.0",
  "UiPath.System.Activities": "25.10.4",
  "UiPath.Testing.Activities": "25.10.0",
  "UiPath.UIAutomation.Activities": "25.10.24",
  "UiPath.WebAPI.Activities": "2.3.2",
  "UiPathTeam.Gmail.Activities": "2.0.0"
}
```

### Cerințe Adiționale

- ✅ Cont Gmail configurat pentru GSuite Activities
- ✅ Acces la UiPath Orchestrator (opțional, pentru Queue)
- ✅ Conexiune internet stabilă
- ✅ Acces la BestJobs.ro și eJobs.ro

---

## 🚀 Instalare și Configurare

### Pasul 1: Clonare Proiect

```bash
git clone https://github.com/your-username/Job-Scraper-RPA.git
cd Job-Scraper-RPA
```

### Pasul 2: Deschidere în UiPath Studio

1. Deschide **UiPath Studio**
2. Click pe **Open** → Navighează la folderul proiectului
3. Selectează fișierul `project.json`
4. Așteaptă instalarea dependențelor

### Pasul 3: Configurare Config.xlsx

Deschide `Data/Config.xlsx` și configurează următoarele secțiuni:

#### Sheet: Settings

| Name | Value | Descriere |
|------|-------|-----------|
| `OrchestratorQueueName` | JobScraperQueue | Numele Queue-ului din Orchestrator |
| `OrchestratorQueueFolder` | Default | Folderul Queue-ului |
| `logF_BusinessProcessName` | Job Scraper RPA | Numele procesului pentru logging |
| `MaxRetryNumber` | 3 | Număr maxim de reîncercări |

#### Sheet: Constants

| Name | Value | Descriere |
|------|-------|-----------|
| `MaxWaitTime` | 30 | Timp maxim de așteptare (secunde) |
| `DefaultTimeout` | 30000 | Timeout default (milisecunde) |

#### Sheet: Assets

| Name | Asset | Descriere |
|------|-------|-----------|
| `GmailCredential` | GmailCred | Credențiale Gmail din Orchestrator |

### Pasul 4: Configurare Credențiale

#### Opțiunea A: Orchestrator Assets
1. În Orchestrator, creează un Asset de tip **Credential**
2. Denumește-l conform valorii din Config.xlsx
3. Introduce credențialele Gmail (email + app password)

#### Opțiunea B: Windows Credential Manager
1. Deschide **Control Panel** → **Credential Manager**
2. Click **Windows Credentials** → **Add a generic credential**
3. Completează:
   - **Internet or network address**: `GmailCred`
   - **User name**: email-ul tău Gmail
   - **Password**: App Password Gmail


### Pasul 5: Creare Queue (Opțional)

În UiPath Orchestrator:
1. Navighează la **Queues**
2. Click **Add Queue**
3. Configurează:
   - **Name**: `JobScraperQueue`
   - **Max retries**: 3
   - **Unique Reference**: No

---

## 📖 Utilizare

### Rulare din UiPath Studio

1. Deschide proiectul în UiPath Studio
2. Selectează `Main.xaml`
3. Click **Run** sau apasă `F5`

### Rulare cu Parametri

```
Main.xaml acceptă următorii parametri opționali:

- in_OrchestratorQueueName (String): Numele queue-ului
- in_OrchestratorQueueFolder (String): Folderul queue-ului
```

### Adăugare Job în Queue

Pentru a adăuga un job de procesare în Queue, creează un Queue Item cu următorul payload:

```json
{
  "Keyword": "Software Developer",
  "Location": "Cluj-Napoca",
  "SeniorityLevel": "Mid-Level (2-5 ani)",
  "JobType": "Full-time",
  "MaxResults": 50
}
```

### Parametri Acceptați

| Parametru | Tip | Valori Acceptate | Descriere |
|-----------|-----|------------------|-----------|
| `Keyword` | String | Orice text | Cuvânt cheie pentru căutare |
| `Location` | String | București, Cluj-Napoca, Timișoara, etc. | Oraș sau regiune |
| `SeniorityLevel` | String | Entry (0-2 ani), Mid-Level (2-5 ani), Senior (5-10 ani), Executive (10+ ani) | Nivel experiență |
| `JobType` | String | Full-time, Part time, Remote, Hybrid | Tipul angajării |
| `MaxResults` | Integer | 1-100 | Număr maxim rezultate per platformă |

### Exemple Utilizare

#### Căutare Job Developer în Cluj
```json
{
  "Keyword": "Developer",
  "Location": "Cluj",
  "SeniorityLevel": "Mid-Level (2-5 ani)",
  "JobType": "Full-time",
  "MaxResults": 25
}
```

#### Căutare Job Remote pentru Senior
```json
{
  "Keyword": "Data Engineer",
  "Location": "",
  "SeniorityLevel": "Senior (5-10 ani)",
  "JobType": "Remote",
  "MaxResults": 50
}
```

---


## 🔧 Componente Detaliate

### Main.xaml
**Entry Point** - Implementează State Machine-ul REFramework

| State | Descriere | Tranziții |
|-------|-----------|-----------|
| Initialize | Încarcă setări și pregătește mediul | → Get Transaction / End Process |
| Get Transaction | Obține următorul item din Queue | → Process / End Process |
| Process Transaction | Execută logica de business | → Get Transaction / End Process |
| End Process | Închide aplicațiile și curăță | Exit |

### Process_Keyword.xaml
**Business Orchestrator** - Coordonează procesul de scraping

**Input:**
- `in_Keyword` (String)
- `in_Location` (String)
- `in_SeniorityLevel` (String)
- `in_JobType` (String)
- `in_MaxResults` (Int32)

**Output:**
- `out_JobResults` (DataTable)

### Scrape_eJobs.xaml / Scrape_BestJobs.xaml
**Web Scrapers** - Extrag date de pe platforme

**Coloane DataTable Output:**
| Coloană | Tip | Descriere |
|---------|-----|-----------|
| JobTitle | String | Titlul postului |
| Company | String | Numele companiei |
| Location | String | Locația jobului |
| SeniorityLevel | String | Nivel experiență |
| JobType | String | Tip angajare |
| Salary | String | Salariu (dacă e disponibil) |
| URL | String | Link către anunț |
| Source | String | Platforma sursă |
| PostedDate | String | Data publicării |

### AI.xaml
**AI Analysis** - Procesează rezultatele cu inteligență artificială

**Funcționalități:**
- Analiza tendințelor din piața muncii
- Identificarea oportunităților relevante
- Generarea rapoartelor în format structurat
- Recomandări personalizate

### SendEmail.xaml
**Email Sender** - Trimite rezultatele prin Gmail

**Input:**
- `in_To` (String) - Destinatar
- `in_Subject` (String) - Subiect
- `in_Body` (String) - Corp email
- `in_AttachmentPath` (String) - Cale atașament (opțional)

---

## ⚙️ Configurare Avansată

### Modificare Timeout-uri

În `Config.xlsx` → Sheet `Constants`:

```
MaxWaitTime = 60          # Timp maxim așteptare element (secunde)
DefaultTimeout = 60000    # Timeout default (milisecunde)
```

### Configurare Retry Logic

În `Config.xlsx` → Sheet `Settings`:

```
MaxRetryNumber = 5        # Număr maxim reîncercări
```

```

---



## 🚨 Tratarea Erorilor

### Tipuri de Excepții

| Tip | Descriere | Comportament |
|-----|-----------|--------------|
| **Business Rule Exception** | Eroare de business logic | Tranzacție marcată Failed, fără retry |
| **System Exception** | Eroare sistem/tehnică | Retry conform `MaxRetryNumber` |

### Screenshot pe Erori

La apariția unei System Exception:
1. Se capturează automat screenshot
2. Se salvează în `Exceptions_Screenshots/`
3. Numele fișierului: `{ProcessName}_{Timestamp}.png`

### Logging

Toate evenimentele sunt logate în:
- UiPath Robot Logs
- Orchestrator Logs (dacă e conectat)
- Output Panel (în Studio)

---




</div>
