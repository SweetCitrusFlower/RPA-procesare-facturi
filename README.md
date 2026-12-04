# 🧾 Robot RPA – Procesarea facturilor (UiPath)

Robot software construit în **UiPath Studio** pentru automatizarea fluxului complet de gestionare a facturilor primite pe email: descărcarea atașamentelor PDF, extragerea și validarea datelor, centralizarea lor în Excel, înregistrarea într-o aplicație web și trimiterea de remindere pentru facturile care se apropie de scadență.

---

## 📋 Cuprins

- [Prezentare generală](#-prezentare-generală)
- [Funcționalități](#-funcționalități)
- [Arhitectura proiectului](#-arhitectura-proiectului)
- [Fișierul de configurare](#-fișierul-de-configurare)
- [Formularul web](#-formularul-web-google-forms)
- [Selectori](#-selectori)
- [Tratarea excepțiilor](#-tratarea-excepțiilor)
- [Date de test](#-date-de-test)
- [Cerințe acoperite](#-cerințe-acoperite)
- [Rulare](#-rulare)
- [Echipa](#-echipa)
- [Concepte cheie](#-concepte-cheie)

---

## Prezentare generală

Robotul preia toate sarcinile repetitive pe care un angajat dintr-o firmă le face deja: primește facturi pe email, le deschide una câte una, copiază datele într-un Excel, le introduce manual în sistemul de contabilitate (ERP) și urmărește scadențele:

```
Config.xlsx ──► Email ──► PDF-uri ──► Extragere date ──► Validare
                                                            │
              ┌─────────────────────────────────────────────┤
              ▼                       ▼                     ▼
     Excel centralizator      Formular web (UI)     Listă de excepții
              │
              ▼
     Remindere pe email (facturi cu scadență apropiată)
```

---

## Funcționalități

### 1. Încărcarea configurației
- Citește la pornire fișierul **`Config.xlsx`**, care conține căile de foldere, adresele de email, URL-ul formularului și alți parametri.
- Nimic nu este hardcodat în workflow-uri, deci robotul poate fi mutat pe alt calculator sau în alt mediu doar prin modificarea configurației.

### 2. Preluarea facturilor din email
- Se conectează la căsuța de email și citește mesajele primite care au facturi atașate.
- Salvează atașamentele PDF într-un folder dedicat, definit în configurație.

### 3. Extragerea datelor din facturi
Pentru fiecare factură se extrag:

| Câmp | Descriere |
|---|---|
| Furnizor | Numele firmei emitente |
| Număr factură | Identificatorul facturii |
| Data emiterii | Data la care a fost emisă factura |
| Data scadenței | Termenul de plată |
| Total | Suma de plată |

Robotul gestionează două tipuri de PDF:
- **PDF nativ** (conține text real) → activitatea `Read PDF Text`
- **PDF imagine** (scanat sau screenshot) → activitatea `Read PDF with OCR`

Extragerea se face în două variante:
- **Varianta de bază:** text extras + manipulare de stringuri / expresii regulate (regex).
- **Varianta AI (bonus):** **Document Understanding** cu extractorul pre-antrenat pentru facturi (*Invoices*), care înlocuiește regulile regex.

### 4. Validarea datelor
Fiecare factură este verificată înainte de procesare:
- totalul este un număr valid;
- data scadenței este o dată validă;
- niciun câmp obligatoriu nu lipsește.

Facturile care nu trec validarea sunt mutate într-o **listă de excepții**, iar restul fluxului continuă cu celelalte facturi.

### 5. Centralizarea în Excel
- Datele facturilor valide sunt scrise într-un **Excel centralizator**, o singură evidență pentru toate facturile procesate.

### 6. Înregistrarea în aplicația web
- Robotul deschide formularul web **„Înregistrare factură”** (Google Forms), care simulează sistemul de contabilitate al firmei.
- Pentru fiecare factură: completează câmpurile, alege moneda din dropdown, bifează statusul, apasă **Submit**, apoi **„Trimite alt răspuns”** pentru următoarea factură.
- Răspunsurile ajung automat într-un **Google Sheet** asociat formularului.

### 7. Remindere pentru scadențe
- Identifică facturile a căror scadență cade în următoarele **X zile** (X configurabil).
- Trimite automat un **email de reminder** pentru fiecare dintre ele.

### 8. Orchestrator (opțional)
- Parametrii pot fi stocați ca **Assets** în UiPath Orchestrator.
- Robotul poate fi rulat automat printr-un **Schedule** (de exemplu zilnic).

---

## Arhitectura proiectului

Proiectul este împărțit în mai multe fișiere `.xaml`, fiecare responsabil de o etapă și invocat din `Main.xaml`. Astfel, fiecare workflow poate fi testat separat, iar membrii echipei pot lucra în paralel fără conflicte.

```
ProcesareFacturi/
├── Main.xaml                    # Orchestrează întregul flux
├── Config.xlsx                  # Setările robotului
├── Workflows/
│   ├── CitireConfig.xaml        # Încarcă setările din Config.xlsx
│   ├── CitireEmail.xaml         # Citește mailurile și salvează atașamentele
│   ├── ExtragereDate.xaml       # Read PDF Text / OCR / Document Understanding
│   ├── ValidareDate.xaml        # Validează câmpurile, generează excepții
│   ├── ScriereExcel.xaml        # Scrie în Excelul centralizator
│   ├── CompletareFormular.xaml  # Introduce facturile în formularul web
│   └── TrimitereRemindere.xaml  # Emailuri pentru scadențele apropiate
├── Data/
│   ├── Input/                   # PDF-urile descărcate din email
│   ├── Output/                  # Excelul centralizator
│   └── Exceptii/                # Facturile invalide
└── README.md
```

**Tipuri de variabile folosite:** `String`, `DataTable` (date citite din Excel), `DataRow` (în bucle `For Each Row`), `List` (lista de fișiere PDF).

---

## Fișierul de configurare

`Config.xlsx` este citit la începutul execuției și conține, de exemplu:

| Cheie | Exemplu de valoare | Rol |
|---|---|---|
| `InputFolder` | `Data\Input` | Unde se salvează PDF-urile |
| `OutputExcel` | `Data\Output\Centralizator.xlsx` | Excelul centralizator |
| `ExceptionsFolder` | `Data\Exceptii` | Unde ajung facturile invalide |
| `EmailAccount` | `facturi@firma.ro` | Căsuța din care se citesc facturile |
| `ReminderEmail` | `contabilitate@firma.ro` | Destinatarul reminderelor |
| `FormURL` | `https://docs.google.com/forms/...` | Adresa formularului web |
| `ReminderDays` | `7` | Fereastra X de zile pentru remindere |

---

## Formularul web (Google Forms)

Formularul „Înregistrare factură” ține locul unui ERP real și conține:

| Câmp | Tip |
|---|---|
| Furnizor | Text |
| Număr factură | Text |
| Data emiterii | Dată |
| Data scadenței | Dată |
| Total | Număr |
| Monedă | Dropdown: RON / EUR |
| Status | Radio: Plătită / Neplătită |

Completarea unei singure facturi implică deja numeroase interacțiuni UI (tastare, click-uri, selecție din dropdown, navigare), deci una-două facturi depășesc pragul minim de 15 interacțiuni.

---

## Selectori

Google Forms generează clase CSS cu nume aleatorii (de exemplu `class='whsOnd zHQkBf'`), care se pot schimba oricând. De aceea robotul **nu** se bazează pe ele, ci pe:

- **atribute stabile**, precum `aria-label` sau textul întrebării;
- **wildcard-uri** (`*`, `?`) pentru părțile care variază;
- **selectori dinamici**, care conțin o variabilă:
  - alegerea monedei din dropdown: `aaname='{{moneda}}'`
  - elemente identificate după numărul facturii sau numele furnizorului.

---

## 🛡 Tratarea excepțiilor

| Mecanism | Utilizare |
|---|---|
| `Try Catch` | Prinde erorile din fiecare workflow fără să oprească întregul robot |
| `Throw` | Aruncă excepții de business pentru date invalide (total lipsă, dată greșită etc.) |
| `Retry Scope` | Reîncearcă acțiunile instabile (încărcarea formularului, conectarea la email) |
| `Element Exists` / `Check App State` | Verifică dacă un element UI există înainte de interacțiune |

Facturile cu probleme ajung în lista de excepții, iar procesarea continuă cu următoarele.

---

## Date de test

Datele de test sunt create de echipă, fără surse externe:
- **5–6 facturi** scrise în Word și salvate ca **PDF nativ**;
- **1–2 facturi** printate și scanate sau salvate ca screenshot (**PDF imagine**).

Robotul este testat pe **5 seturi de date diferite**, pentru a demonstra că nu există valori hardcodate.

---

## Cerințe acoperite

| # | Cerință | Implementare |
|---|---|---|
| 1 | Mai multe fișiere `.xaml` invocate din Main | Câte un workflow pe etapă |
| 2 | Variabile String, DataTable, DataRow, List | Folosite natural în flux |
| 3 | Excel – citire + scriere | Config.xlsx + Excel centralizator |
| 4 | PDF nativ + imagine | Read PDF Text + Read PDF with OCR |
| 5 | UI, minimum 15 interacțiuni | Completarea formularului web |
| 6 | Minimum 4 excepții tratate | Try Catch, Throw, Retry Scope, Element Exists |
| 7 | Funcționează pe 5 date de test | Testare pe 5 seturi |
| 8 | 2 selectori dinamici | Monedă, număr factură / furnizor |
| 11 | Orchestrator (opțional) | Asset sau Schedule |
| 12 | AI – Document Understanding | Extractorul pre-antrenat *Invoices* |
| 14 | Fișier de configurare | Config.xlsx |

---

## Rulare

1. Deschide proiectul în **UiPath Studio**.
2. Completează `Config.xlsx` cu căile, adresele de email și URL-ul formularului.
3. Asigură-te că pachetele necesare sunt instalate (Excel, Mail, PDF, UI Automation, iar pentru varianta AI și Document Understanding).
4. Trimite facturile de test pe adresa configurată.
5. Rulează `Main.xaml`.
6. Verifică rezultatele:
   - Excelul centralizator din `Data/Output`;
   - răspunsurile din Google Sheet-ul formularului;
   - facturile invalide din `Data/Exceptii`;
   - emailurile de reminder trimise.

---

## Echipa

| Membru | Nume | Workflow-uri | Cerințe |
|---|---|---|---|
| #1 | Hancu Alexandru-Andrei (@SweetCitrusFlower) | Main, Config, citire email, salvare atașamente, trimitere remindere | 1, 10, 11, 14 |
| #2 | Marinica Liviu (@LiviuMm)| Extragere din PDF (nativ + OCR), Document Understanding | 4, 12 |
| #3 | | Excel centralizator, completare formular web | 3, 5, 8 |
| Toți | - |Excepții în workflow-urile proprii, testare pe 5 seturi de date | 2, 6, 7 |

### Etape de dezvoltare
1. Crearea facturilor de test și a formularului web.
2. Fluxul de bază: Config → email → PDF → Excel (extragere cu Read PDF Text + regex).
3. Partea de UI (formularul) cu selectori dinamici.
4. Reminderele pe email.
5. Tratarea excepțiilor (Try Catch, Retry, validări).
6. Înlocuirea extragerii simple cu Document Understanding.
7. Testarea pe cele 5 seturi de date și pregătirea prezentării.