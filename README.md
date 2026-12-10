https://nclex-quiz.pages.dev/


# NCLEX Practice

A small, free study tool I built to help nursing students practice NCLEX-style
questions. It runs entirely in the browser — no accounts, no installs, no
internet connection required once you have the files.

I made this while studying for Pathopharmacology and wanted a fast, no-frills
way to drill practice questions with clear rationales for every answer choice.

## What's inside

The app currently has **2,292 practice questions** across 63 topic banks,
organized into twelve courses you can switch between with tabs on the start
screen. Each course can be studied topic by topic, or "mixed" — every question
in that course, shuffled.

**Pathopharmacology**

| Topic | Questions |
| --- | --- |
| Upper GI | 65 |
| Lower GI | 79 |
| Neoplasms & Cancer | 99 |
| Migraine · Insomnia · Seizures | 70 |

**Med-Surg**

| Topic | Questions |
| --- | --- |
| Anemia | 40 |
| Lower GI | 40 |
| Kidney | 41 |
| Endocrine | 41 |
| Fluids & Electrolytes | 30 |

**Pathofarm Final**

| Topic | Questions |
| --- | --- |
| Substance Use & Addiction | 30 |
| Neuro & Neuromuscular | 30 |
| Endocrine | 30 |
| Bone & Reproductive Health | 30 |
| Mental Health Meds | 30 |

**Med-Surg Final**

| Topic | Questions |
| --- | --- |
| Palliative & Hospice | 31 |
| Parkinson's & Dementia | 32 |
| Male GU | 30 |
| Breast | 32 |
| STIs & HIV/AIDS | 30 |
| Musculoskeletal | 30 |
| Dermatology | 32 |

**Acute Care Exam 1**

| Topic | Questions |
| --- | --- |
| Dysrhythmias, DVT/PE & Aorta | 30 |
| Cardiac (ACS, PCI, CABG, Valves) | 30 |
| Stroke | 30 |
| ICP, Spinal Cord & Seizures | 30 |

**Maternity Exam 1**

| Topic | Questions |
| --- | --- |
| Maternal Health, Roles & Fetal Development | 20 |
| Prenatal Assessment & Adaptations | 20 |
| Prenatal Testing, Vaccines & Nutrition | 20 |
| Labor Process & Intrapartum Care | 20 |
| Fetal Monitoring & Labor Pain Management | 20 |

**Peds Exam 1**

| Topic | Questions |
| --- | --- |
| Week 1 — Atraumatic Care & Health Assessment | 40 |
| Week 2 — Infant Development & Newborns at Risk | 40 |
| Week 3 — Toddler & Preschool Development | 40 |
| Week 4 — School-Age & Adolescent | 40 |
| Week 5 — Infectious & Respiratory Disorders | 40 |

**Acute Care Exam 2**

| Topic | Questions |
| --- | --- |
| Week 5 — Shock | 50 |
| Week 6 — Burns | 50 |
| Week 7 — Acute Respiratory | 50 |
| Week 8 — Acute GI | 50 |

**Maternity Exam 2**

| Topic | Questions |
| --- | --- |
| Week 5 — Lactation | 50 |
| Week 6 — Postpartum | 50 |
| Week 7 — Complications | 50 |
| Week 8 — Newborn | 50 |

**Peds Exam 2**

| Topic | Questions |
| --- | --- |
| Week 6 — Immunologic & Sensory | 50 |
| Week 7 — Cardiovascular | 50 |
| Week 8 — Neurologic | 50 |
| Week 9 — Musculoskeletal | 50 |

**Acute Care Final**

| Topic | Questions |
| --- | --- |
| Blood Transfusions | 40 |
| Urinary & Renal | 40 |
| Acute Endocrine | 40 |
| Fractures & Repairs | 40 |

**Maternity Final**

| Topic | Questions |
| --- | --- |
| Week 1 — Fetal Development, Genetics & Framework | 20 |
| Week 2 — Normal Pregnancy & Prenatal Care | 20 |
| Week 3 — Labor, Birth & Fetal Monitoring | 20 |
| Week 5 — Newborn Feeding & Lactation | 20 |
| Week 6 — Normal Postpartum | 20 |
| Week 7 — Antepartum Complications & Emergencies | 20 |
| Week 8 — Newborn Care & Assessment | 20 |
| Week 9 — Benign Gynecologic Issues | 20 |
| Week 10 — Menstrual Issues | 20 |
| Week 11 — Sexual Health, STIs & IPV | 20 |
| Week 12 — Breast & Gynecologic Complications | 20 |
| Week 13 — Family Planning & Infertility | 20 |

The banks are kept separate by course — for example, the Med-Surg Lower GI bank
is distinct from the Pathopharm Lower GI bank, and the Pathofarm Final Endocrine
bank is distinct from the Med-Surg Endocrine bank.

Every question is written in NCLEX style and includes:

- A realistic client scenario or knowledge stem
- An **explanation for every option** — not just the right one — so you learn
  why the wrong answers are wrong
- **Select all that apply (SATA)** questions where appropriate
- Answer shuffling so you can't memorize positions

## How to use it

**Option 1 — just open it.** Download or clone the repo and open `index.html`
in any web browser. That's it. It works straight from your file system.

**Option 2 — GitHub Pages.** If you host this repo with GitHub Pages, the quiz
is available at your Pages URL and you can study from your phone.

## For studying vs. adding your own questions

The questions live as plain, human-readable files in the `questions/` folder —
one JSON file per topic. If you want to add or edit questions:

1. Edit the relevant file in `questions/` (e.g. `questions/upper-gi.json`).
2. Run the build script to regenerate the file the app loads:
   ```
   python3 build.py
   ```
3. Open `index.html` to see your changes.

Each question follows this shape:

```json
{
  "stem": "A client reports ... Which finding should the nurse expect?",
  "options": ["Option A", "Option B", "Option C", "Option D"],
  "answer": 1,
  "rationale": {
    "correct": "Why Option B is right.",
    "incorrect": [
      "Why Option A is wrong.",
      "Why Option C is wrong.",
      "Why Option D is wrong."
    ]
  }
}
```

For SATA questions, add `"type": "sata"` and make `answer` a list of the
correct option indexes.

## A note

These questions were written for personal study and are not affiliated with the
NCLEX or the NCSBN. They're meant as a practice aid — always study from your
course materials and verified resources too. Good luck on your exams! 🩺
