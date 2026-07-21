# 📊 Generate Yearly Report - Performer (Windows)

![UiPath](https://img.shields.io/badge/UiPath-REFramework-FA4616?style=for-the-badge&logo=uipath&logoColor=white)
![NET Framework](https://img.shields.io/badge/.NET_6-Windows-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)

Componenta **Performer** din ciclul de procesare automatizată a rapoartelor anuale (*Yearly Report Generation*). Proiectul este dezvoltat pe baza **Robotic Enterprise Framework (REFramework)** pentru arhitectura modernă Windows (.NET 6).

## 🚀 Ce face proiectul?

* **Preluare Tranzacții:** Prelucrează fiecare item individual extras din UiPath Orchestrator Queue (populat anterior de Dispatcher).
* **Descarcare & Centralizare:** Descarcă rapoartele lunare în format `.xlsx` pentru fiecare furnizor (`Tax ID`), le unește într-un singur fișier Excel anulat (`.xlsx`) și creează raportul final.
* **Upload & Confirmare:** Încarcă raportul anual consolidat în ACME System 1, obține codul unic de confirmare și actualizează statusul tranzacției în platformă.

## 📁 Structura proiectului

Generate_Yearly_Report_Performer_Windows/
├── Data/
│   ├── Config.xlsx                     # Setări de mediu, Assets și Queue Name
│   ├── Reports/                        # Workspace local pentru consolidarea rapoartelor
│   └── Temp/                           # Fișiere temporare de lucru
├── Exceptions_Screenshots/              # Capturi de ecran salvate automat în caz de eroare
├── Framework/                          # Modulele standard REFramework
├── System1/                            # Workflow-uri specifice ACME System 1
├── Main.xaml                           # Orchestratorul principal
├── Process.xaml                        # Modulul principal de execuție a tranzacțiilor
└── project.json                        # Dependențe și configurație

## ⚙️ Configurare & Setări (`Data/Config.xlsx`)

* **`OrchestratorQueueName`**: `YearlyReport_Performer_Queue`
* **`ACME_Url`**: `https://acme-test.uipath.com/`
* **`ACME_Credential`**: `ACME_User_Credentials`
* **`MaxRetryNumber`**: `0` (Reîncercările sunt gestionate direct de regulile din Orchestrator)

## 🛠️ Cum se folosește?

1. Asigură-te că Dispatcher-ul a rulat și există itemi disponibili în `YearlyReport_Performer_Queue`.
2. Clonează repository-ul:
   git clone https://github.com/NicoriciIoan/Generate_Yearly_Report_Performer_Windows.git
3. Deschide `Main.xaml` în UiPath Studio și dă-i **Run**.

---
**Developer:** Nicorici Ioan  
**Profil:** Electronică Aplicată, Facultatea de Electronică, Telecomunicații și Tehnologia Informației (ETTI) - POLITEHNICA București
