# Branch Protection Stappen voor stay4s-grokphone-flexbank

**Doel:** Bescherm `main` en `develop` tegen directe pushes en zorg voor codekwaliteit via reviews en checks.

**Aanbevolen voor:** Stay4S Grokphone FlexBank project (GitHub Flow)

---

## 🔐 Stappen om Branch Protection in te stellen (GitHub UI)

### 1. Navigeer naar de repository
- Ga naar: https://github.com/hetnieuwebeginbv-glitch/stay4s-grokphone-flexbank
- Klik op **Settings** (rechtsboven, naast Insights)

### 2. Open Branch protection rules
- Klik links in het menu op **Branches**
- Klik op **Add rule** (of **Edit** als er al een rule is)

### 3. Stel de regel in voor `main` (Productie branch)

**Branch name pattern:** `main`

**Vink de volgende opties aan (aanbevolen):**

- [x] **Require a pull request before merging**
  - Required approvals: **1**
  - [x] Dismiss stale pull request approvals when new commits are pushed
  - [x] Require review from Code Owners (indien je een CODEOWNERS bestand hebt)

- [x] **Require status checks to pass before merging**
  - [x] Require branches to be up to date before merging
  - Voeg status checks toe (bijv. als je later GitHub Actions toevoegt: "lint", "test")

- [x] **Require signed commits** (optioneel, voor extra veiligheid)

- [x] **Include administrators** (zorg dat admins ook de regels moeten volgen)

- [x] **Restrict who can push to matching branches**
  - Alleen maintainers / core team (bijv. jezelf + 1-2 devs)

- [x] **Allow force pushes** → **OFF** (nooit toestaan op main)
- [x] **Allow deletions** → **OFF**

**Klik op Create** of **Save changes**.

### 4. Herhaal voor `develop` (Integratie branch)

**Branch name pattern:** `develop`

**Instellingen (iets soepeler dan main):**

- [x] Require a pull request before merging
  - Required approvals: **1**
- [x] Require status checks to pass before merging
- [ ] Require branches to be up to date (optioneel, kan relaxed zijn)
- [x] Include administrators
- [x] Restrict who can push
- Allow force pushes: **OFF**

**Klik op Create**.

### 5. Extra aanbevelingen

#### CODEOWNERS bestand (optioneel maar sterk aangeraden)
Maak een bestand `.github/CODEOWNERS` met:

```
# Default owners for everything
* @hetnieuwebeginbv-glitch

# Core modules
/docs/ @hetnieuwebeginbv-glitch
/src/ @hetnieuwebeginbv-glitch
.feature/ @hetnieuwebeginbv-glitch
```

#### Status checks toevoegen (later)
Wanneer je GitHub Actions workflows toevoegt (bijv. `lint.yml` of `test.yml`), verschijnen ze automatisch als status checks die je kunt vereisen.

#### Notificaties
- Ga naar **Settings > Notifications** en stel in dat je meldingen krijgt bij PRs en failed checks.

---

## 📊 Huidige Status (27 mei 2026)

- `main` → Bescherming **nog niet ingesteld** (doe dit direct na dit document)
- `develop` → Bescherming **nog niet ingesteld**
- Feature branches → Geen bescherming nodig (worden weggegooid na merge)

**Tip:** Stel de protection rules in **vóórdat** je de eerste echte feature PR opent.

---

## 🚨 Belangrijke Notities

- **Nooit direct pushen** naar `main` of `develop` (ook niet als admin).
- Alle changes gaan via Pull Requests.
- Dit zorgt voor:
  - Betere codekwaliteit
  - Minder bugs in productie
  - Duidelijke geschiedenis
  - Verplichte reviews

**Hulp nodig?** Open een issue met label `documentation` of vraag Grok om hulp.

---

*Dit document is onderdeel van de officiële Git workflow voor het Stay4S Grokphone FlexBank project.*