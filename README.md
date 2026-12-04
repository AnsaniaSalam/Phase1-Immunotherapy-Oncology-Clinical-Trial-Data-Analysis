<!-- BANNER -->
<p align="center">
  <img src="05_Images/banner.svg" width="100%" alt="Phase 1 Trial Data Analysis of Intralesional Active Vaccine Immunotherapy in Advanced Skin Carcinoma: MCC or cSCC" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pduration=2500&duration=3500&pause=900&color=0F766E&center=true&vCenter=true&width=820&lines=Tables+%C2%B7+Listings+%C2%B7+Figures;ADaM+%E2%86%92+SAS+programs+%E2%86%92+TLF;Kaplan-Meier+%C2%B7+Waterfall+%C2%B7+TEAE+%C2%B7+RECIST+1.1" alt="typing" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SAS-9.4%20%7C%20Studio-0B1220?style=for-the-badge" />
  <img src="https://img.shields.io/badge/CDISC-SDTM%20%2F%20ADaM-0F766E?style=for-the-badge" />
  <img src="https://img.shields.io/badge/RECIST-1.1-0891B2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Domain-Oncology-334155?style=for-the-badge" />
  <img src="https://img.shields.io/badge/PROC-LIFETEST-D97706?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Phase-1-0F766E?style=flat-square" />
  <img src="https://img.shields.io/badge/Indication-MCC%20%7C%20cSCC-0B1220?style=flat-square" />
  <img src="https://img.shields.io/badge/Status-Completed-2ea44f?style=flat-square" />
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square" />
</p>

<p align="center">🎗️ &nbsp; 🔬 &nbsp; 💉 &nbsp; 🩺 &nbsp; 🧬 &nbsp; 📊</p>

---

## 📌 About the Project

This project uses **SAS 9.4 (SAS Studio)** to produce the **Tables, Listings and Figures (TLFs)** for a Phase 1 clinical trial of intralesional immunotherapy, where an active vaccine is injected directly into the tumour lesion. The trial enrolled patients with advanced skin carcinoma of two types: **Merkel cell carcinoma (MCC)** and **cutaneous squamous cell carcinoma (cSCC)**.

The programs read seven CDISC ADaM analysis datasets and generate the safety, laboratory, response and survival outputs expected in a clinical study report: treatment-emergent adverse event (TEAE) tables, laboratory toxicity grades, best overall response by RECIST 1.1, Kaplan-Meier plots for progression-free survival (PFS) and overall survival (OS), and waterfall plots of target lesion change.

> [!NOTE]
> 💡 **In short:** ADaM datasets go in, and submission-style Tables, Listings and Figures come out.

<p align="center">
  <img src="https://img.shields.io/badge/7-ADaM%20datasets-0B1220?style=for-the-badge" />
  <img src="https://img.shields.io/badge/3-output%20types-0F766E?style=for-the-badge" />
  <img src="https://img.shields.io/badge/PFS%20%2B%20OS-Kaplan--Meier-0891B2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/RECIST-1.1%20response-D97706?style=for-the-badge" />
</p>

---

## 🧬 Background

### 🔹 Why clinical trials need careful data analysis

A Phase 1 trial is the first step of testing a new treatment in people. Its main goals are to assess **safety and tolerability**, understand how the body handles the treatment, and look for early signs of anti-tumour activity. In oncology, the data from such a trial has to be summarised accurately, consistently and in a way that regulators and clinicians can review. That is the job of the statistical programmer: turning study data into the **Tables, Listings and Figures (TLFs)** that go into a clinical study report.

### 🔹 CDISC standards: SDTM and ADaM

**CDISC** (Clinical Data Interchange Standards Consortium) publishes the standard data structures used in clinical research. Using them makes data traceable, reviewable and comparable across studies, and regulators such as the FDA expect them in submissions.

| Standard | Purpose | Role in this project |
|:--|:--|:--|
| **SDTM** (Study Data Tabulation Model) | Standard structure for the data as collected in the study, organised into domains such as demographics, adverse events and labs | Source data that the ADaM datasets are built from |
| **ADaM** (Analysis Data Model) | Analysis-ready datasets with derived variables, such as population flags, baseline values, response and time-to-event endpoints | Direct input to every program in this repository |
| **TLFs** | Final summary tables, patient listings and figures | The outputs this repository produces |

### 🔹 Why SAS

SAS is widely used in the pharmaceutical and clinical research industry for statistical programming and for producing submission-ready outputs. It is well suited to this work because of its validated procedures, such as `PROC LIFETEST` for survival analysis, and its reporting tools, such as `ODS RTF` and `PROC REPORT`, which produce formatted tables and listings. SAS is one of several accepted tools. What regulators require is standardised data and traceable results, not a specific language.

### 🔹 Why these analyses

- ⚠️ **TEAE tables** summarise adverse events that started or worsened after treatment began, the core of a safety assessment.
- 🧪 **Laboratory toxicity grades** show whether lab values moved into clinically concerning ranges.
- 🎗️ **RECIST 1.1 best overall response** classifies how tumours responded to treatment in a standard way.
- 📉 **Kaplan-Meier plots** estimate progression-free survival (PFS) and overall survival (OS) while handling patients who have not yet had the event.
- 🌊 **Waterfall plots** show each patient's best change in tumour size, so the spread of response is visible at a glance.

---

## 🧾 Study at a Glance

| | |
|:--|:--|
| 🧪 **Phase** | Phase 1 |
| 🎗️ **Indication** | Advanced Merkel cell carcinoma (MCC) or cutaneous squamous cell carcinoma (cSCC) |
| 💉 **Intervention** | Intralesional immunotherapy with an active vaccine |
| 📏 **Response criteria** | RECIST 1.1 |
| 📐 **Data standards** | CDISC SDTM and ADaM |
| 💻 **Software** | SAS 9.4 (SAS Studio) |
| 📊 **Deliverables** | Tables, Listings and Figures |

---

## 🔒 Data and Confidentiality

The programs in this repository read seven ADaM analysis datasets (`ADSL`, `ADAE`, `ADLB`, `ADVS`, `ADRS`, `ADTTE` and `ADEFF`). SDTM materials were provided for the study. The input datasets are not included, and no participant-level data or protected health information (PHI) is hosted here. The repository contains the SAS programs and a selected set of outputs approved for public sharing.

> [!IMPORTANT]
> 🔐 Following clinical confidentiality standards, no participant-level data is published in this repository.

---

## 🔄 How the Project Flows

```mermaid
flowchart LR
    A[🗂️ SDTM domains] --> B[📐 ADaM datasets]
    B --> C[💻 SAS programs]
    C --> D[▦ Tables]
    C --> E[🧾 Listings]
    C --> F[📈 Figures]
    style A fill:#0B1220,color:#fff,stroke:none
    style B fill:#0F766E,color:#fff,stroke:none
    style C fill:#0891B2,color:#fff,stroke:none
    style D fill:#14B8A6,color:#0B1220,stroke:none
    style E fill:#5EEAD4,color:#0B1220,stroke:none
    style F fill:#99F6E4,color:#0B1220,stroke:none
```

---

## 📦 Deliverables

| Output | What it shows | Source dataset |
|:--|:--|:--|
| 👥 **Demographics and population tables** | Subject characteristics, treatment assignment and population counts | `ADSL` |
| ⚠️ **TEAE tables** | Treatment-emergent adverse events summarised for the safety profile | `ADAE` |
| 🧪 **Laboratory tables** | Hematology and chemistry results with toxicity grade shifts | `ADLB` |
| 🩺 **Vital signs tables** | Baseline and post-baseline vital signs | `ADVS` |
| 🎗️ **Best overall response** | Tumour response by RECIST 1.1 | `ADRS` |
| 📈 **Efficacy tables** | Secondary endpoints and target lesion measurements | `ADEFF` |
| 🧾 **Patient listings** | Subject-level listings of study data | ADaM datasets |
| 📉 **Kaplan-Meier plots** | Progression-free survival and overall survival, estimated with `PROC LIFETEST` | `ADTTE` |
| 🌊 **Waterfall plots** | Best change in target lesion measurements per patient | `ADRS`, `ADEFF` |

---

## 🗂️ Input Datasets

| Dataset | Description | Analytical focus |
|:--|:--|:--|
| `ADSL` | Subject-level analysis dataset | Demographics, treatment arm and population flags |
| `ADAE` | Adverse events analysis dataset | TEAEs and safety profile |
| `ADLB` | Laboratory analysis dataset | Hematology, chemistry and toxicity grade changes |
| `ADVS` | Vital signs analysis dataset | Baseline and post-baseline vital signs |
| `ADRS` | Response analysis dataset | Best overall response (RECIST 1.1) and tumour assessment |
| `ADTTE` | Time-to-event analysis dataset | PFS and OS |
| `ADEFF` | Efficacy analysis dataset | Secondary endpoints and target lesion measurements |

---

## 💻 SAS Techniques Used

<table>
<tr>
<td width="50%" valign="top">

**🔹 Programming**
- Base SAS Data Step
- `PROC SUMMARY` and `PROC FREQ` for summaries
- `PROC TRANSPOSE` for reshaping data

**🔹 Reporting**
- `ODS RTF` and `PROC REPORT` for production-style tables and listings

</td>
<td width="50%" valign="top">

**🔹 Analysis and graphics**
- `PROC LIFETEST` for PFS and OS
- `PROC SGPLOT` for Kaplan-Meier and waterfall plots

**🔹 Clinical standards**
- CDISC ADaM analysis datasets
- RECIST 1.1 response
- TEAE safety summaries

</td>
</tr>
</table>

---

## 📂 Repository Structure

Every name below is a link to that folder or file.

<pre>
📦 Phase1-Immunotherapy-Oncology-Clinical-Trial-Data-Analysis/
│
├── 📁 <a href="01_Tables/">01_Tables/</a>        ← SAS programs for tables (demographics, AE, lab, efficacy)
├── 📁 <a href="02_Listings/">02_Listings/</a>      ← SAS programs for patient listings
├── 📁 <a href="03_Figures/">03_Figures/</a>       ← SAS programs for figures (Kaplan-Meier, waterfall)
├── 📁 <a href="04_OUTPUTS/">04_OUTPUTS/</a>       ← outputs approved for public sharing
│   ├── 📁 <a href="04_OUTPUTS/01_Tables/">01_Tables/</a>      ← formatted RTF/PDF tables
│   ├── 📁 <a href="04_OUTPUTS/02_Listings/">02_Listings/</a>    ← formatted patient listings
│   └── 📁 <a href="04_OUTPUTS/03_Figures/">03_Figures/</a>     ← clinical graphics and plots
├── 📁 <a href="05_Images/">05_Images/</a>        ← README banner
├── 📘 <a href="README.md">README.md</a>          ← this file
└── 📜 <a href="LICENSE">LICENSE</a>            ← MIT License
</pre>

---

## ▶️ Running the Programs

The programs need the matching input ADaM datasets and may need library and path updates to run in another SAS environment. Because the input datasets are not included in this repository, the programs cannot be run from the repository alone. They are provided to show the programming approach and the structure of the outputs.

---

## 📖 Glossary

| Term | Meaning |
|:--|:--|
| **MCC** | Merkel cell carcinoma, a rare, aggressive skin cancer |
| **cSCC** | Cutaneous squamous cell carcinoma, a common type of skin cancer |
| **Intralesional** | Injected directly into the tumour lesion |
| **RECIST 1.1** | Standard criteria for measuring tumour response |

---

## 👩‍💻 Author

<p align="center">
  <b>Ansania Salam</b><br />
  <sub>Clinical Data Programming · Clinical Data Analysis · Biostatistics · Oncology</sub><br /><br />
  <a href="https://www.linkedin.com/in/ansania-salam">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="https://github.com/AnsaniaSalam">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p>

## 📜 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <b>🙏 Thank you for visiting this project.</b><br />
  <sub>Questions, feedback and suggestions are always welcome. If you found it useful, a ⭐ on the repository is much appreciated.</sub>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F766E,50:0F3B45,100:0B1220&height=100&section=footer" alt="footer" />
</p>
