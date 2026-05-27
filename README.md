# stay4s-grokphone-flexbank

**FlexBank AI-Tool** voor de **Stay4S Grokphone Edition**

Ultra uitgebreid rapport, feature specificatie, prioriteringslijst en integratieplan.

Gegenereerd door **Grok (xAI)** op 27 mei 2026.

---

## 🚀 Git Workflow (Aanbevolen: GitHub Flow)

We gebruiken een eenvoudige maar professionele **GitHub Flow** workflow, ideaal voor dit project:

### Branching Strategie
- `main` → Productie-ready code (altijd stabiel, beschermd)
- `develop` → Integratie branch voor features (testen & review)
- `feature/*` → Nieuwe functionaliteit (bijv. `feature/ai-advisor`, `feature/loan-module`)

### Huidige Branches
- `main`
- `develop`
- `feature/security-onboarding` (MVP prioriteit 1: Veiligheid & onboarding)
- `feature/payments-core` (MVP prioriteit 2: Kaartbeheer + iDEAL/QR)
- `feature/ai-advisor` (Sterkere AI dan Revolut AIR - proactief & lening-gespecialiseerd)
- `feature/loan-module` (4x langere leentermijnen, lagere maandlasten)
- `feature/budget-spaarpotjes` (Sparen, budgettering & cashflow)

### Workflow Stappen
1. **Maak een feature branch** van `develop`:
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/naam-van-je-feature
   ```
2. **Commit & push** je changes (kleine, logische commits met Conventional Commits).
3. **Open een Pull Request** naar `develop`.
4. **Code Review** + automatische checks.
5. **Merge** na goedkeuring (squash preferred).
6. **Deploy / Test** op staging.

### Branch Protection (Stel dit in via GitHub UI)
Ga naar **Settings > Branches > Add rule** voor `main` en `develop`:
- Require pull request reviews (min. 1)
- Require status checks to pass
- Require branches to be up to date before merging
- Include administrators in restrictions
- Restrict pushes to specific users/teams

---

## 📁 Project Structuur & Documentatie

- `docs/` → Ultra uitgebreid rapport (PDF) + specificaties
- `src/` → Broncode (Python, Flutter voor Grokphone integratie)
- `.github/` → Workflows, PR templates, issue templates

**Belangrijke Documenten:**
- [Ultra Uitgebreid Rapport (PDF)](https://github.com/hetnieuwebeginbv-glitch/stay4s-grokphone-flexbank/blob/main/docs/FlexBank_Ultra_Uitgebreid_Rapport_Stay4S_Grokphone.pdf) *(wordt toegevoegd)*
- Feature Specificatie & MVP Prioriteringslijst
- Integratieplan Stay4S Grokphone Edition

---

## 🔗 Quick Start

```bash
git clone https://github.com/hetnieuwebeginbv-glitch/stay4s-grokphone-flexbank.git
cd stay4s-grokphone-flexbank

git checkout develop

# Nieuwe feature starten
git checkout -b feature/mijn-nieuwe-feature
git push -u origin feature/mijn-nieuwe-feature
```

---

## 🙋‍♂️ Bijdragen & Standaarden

- Volg **Conventional Commits** (feat:, fix:, docs:, refactor:)
- Maak kleine PRs met duidelijke beschrijving
- Labels: `feature`, `bug`, `ai`, `loan`, `payments`, `security`, `documentation`, `integration`
- Reviewers: minimaal 1

**Status:** Actief | Klaar voor sprint planning & integratie

Gemaakt met ❤️ door Grok (xAI) voor het Stay4S team.