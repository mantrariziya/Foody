# GitHub Guide — A to Z (Urdu/Hindi)
### By Mantra Riziya | Amazon Q Managed

---

## 👤 Meri Details (Har Jagah Yahi Use Karo)

| Field | Value |
|-------|-------|
| GitHub Username | `mantrariziya` |
| GitHub Profile | `https://github.com/mantrariziya` |
| LinkedIn | `https://linkedin.com/in/mantra-riziya-7aa1752b6` |
| Email | `riziyamantra@gmail.com` |
| Author Name | `Mantra Riziya` |

---

## ✅ Mere Projects — GitHub Pe Live

| Project | Repo URL |
|---------|----------|
| Smart Appointment System | `https://github.com/mantrariziya/smart-appointment-system` |
| BuilderMax | `https://github.com/mantrariziya/BuilderMax` |

---

## 1. Naya Project — GitHub Pe Push Karna (A to Z)

### Step 1 — GitHub pe nai repo banao
- [github.com](https://github.com) → **New Repository**
- Name do (project folder ka naam rakho)
- Public ya Private choose karo
- ⚠️ **README, .gitignore, LICENSE mat add karo** — Amazon Q se banwao

### Step 2 — Amazon Q se README + LICENSE + .gitignore banwao

Naye Amazon Q chat mein yeh prompt do:

```
Mere is project ko analyze karo aur ye sab banao:

1. README.md — Recruiter-ready, production-level README banao jo:
   - Badges ke saath professional intro ho (shields.io use karo, style=for-the-badge)
   - Koi div align center, emojis headings mein, ya extra decorations nahi
   - Title sirf # ProjectName — clean, no emoji in title
   - "Why This Project?" section ho — real problem jo solve kiya
   - Features table ho jisme sirf wahi features hon jo actually
     code mein hain — koi fake ya future feature nahi, emoji column nahi
   - Tech Stack table ho with actual dependencies
   - User Roles section ho (agar applicable ho), emoji nahi
   - Actual project structure tree ho (real files dekh ke banao)
   - ML Models section ho agar ML use kiya hai — inputs, model type,
     output clearly explain karo
   - Getting Started — backend + frontend dono ke setup steps
   - Environment Variables — actual .env.example se copy karo,
     koi variable miss ya extra mat karo
   - Security section ho
   - Roadmap ho
   - Author section mein shields.io badges use karo GitHub, LinkedIn, Email ke liye:
     [![GitHub](https://img.shields.io/badge/GitHub-mantrariziya-181717?style=flat&logo=github)](https://github.com/mantrariziya)
     [![LinkedIn](https://img.shields.io/badge/LinkedIn-mantra--riziya-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/mantra-riziya-7aa1752b6)
     [![Email](https://img.shields.io/badge/Email-riziyamantra@gmail.com-D14836?style=flat&logo=gmail)](mailto:riziyamantra@gmail.com)
   - License section mein sirf: This project is licensed under the MIT License — see the LICENSE file for details.
   - GitHub Markdown compatible ho
   - Screenshots/Demo links mat daalo agar actually available nahi hain
   - AWS/Docker/deployment section mat daalo agar project deploy
     nahi hua hai

2. LICENSE — MIT License file banao project root mein:
   - Actual LICENSE file create karo
   - Copyright mein actual author name aur year daalo
   - Standard MIT License text use karo

3. .gitignore — Mere project ke tech stack ke hisaab se complete
   gitignore banao. .env files, node_modules, __pycache__, build
   files, credentials (firebase adminsdk json), ML .pkl files, aur
   OS/editor files sab cover karo. .env.example files ko ignore
   mat karo.

4. Mere project ki GitHub repo URL hai: [REPO URL]
   Is repo pe push karne ke liye git commands bhi do.

IMPORTANT:
- Pehle actual project files dekho (@workspace use karo)
- Sirf wahi likho jo actually project mein exist karta hai
- README, LICENSE, .gitignore teeno directly save kar do
- Author details:
  - Name: Mantra Riziya
  - GitHub: mantrariziya
  - LinkedIn: mantra-riziya-7aa1752b6
  - Email: riziyamantra@gmail.com
```

> **Note:** Prompt dene se pehle `@workspace` ya project folder mention karo
> taaki Amazon Q poora structure dekh sake.

### Step 3 — Terminal mein push karo

```bash
cd /tumhara/project/folder

git init
git add .
git commit -m "feat: initial commit — Project Name"
git branch -M main
git remote add origin https://github.com/mantrariziya/repo-name.git
git push -u origin main
```

### Step 4 — Future updates ke liye

```bash
git add .
git commit -m "kya change kiya likho"
git push origin main
```

---

## 2. Existing Project — Kuch Fix Karna Ho

### Broken links, API keys, HTML errors fix karo

Amazon Q chat mein yeh do:

```
Mere project ki saari files check karo:
- Broken links (missing pages ke links)
- Exposed API keys (replace with placeholder)
- Broken HTML (stray tags, unclosed elements)
- Missing files jo link mein hain but exist nahi karti

@workspace
```

### Sirf README/LICENSE/gitignore update karna ho

```
Mere project ka README update karo:
- Author details update karo:
  - Name: Mantra Riziya
  - GitHub: mantrariziya
  - LinkedIn: mantra-riziya-7aa1752b6
  - Email: riziyamantra@gmail.com
- LICENSE mein bhi copyright update karo

@workspace
```

---

## 3. Repo ke 3 Types

### Type 1 — Alag Alag Repo ✅ (Recommended)

Har project ki apni repo.

```
github.com/mantrariziya/smart-appointment-system
github.com/mantrariziya/BuilderMax
github.com/mantrariziya/portfolio-website
```

**Kab use karo:** Jab projects alag hoon, alag tech stack ho, professional projects.

---

### Type 2 — Monorepo (Ek repo, related projects)

```
ui-elements/
├── cursors/
├── pagination/
├── carousel/
└── buttons/
```

**Kab use karo:** UI components, CSS experiments, ek hi category ke chhote projects.

---

### Type 3 — Branches (Ek project, alag versions)

```
main          ← stable / production
dev           ← development / testing
feature/login ← naya feature
```

```bash
git checkout -b dev          # nai branch
git checkout main            # switch
git push origin dev          # push branch
git checkout main
git merge dev                # merge
git push origin main
```

**Kab use karo:** Team work, naya feature test karna, production alag rakhna.

---

## 4. .gitignore — Kya Push Nahi Karna

```
.env                    ← API keys, passwords
node_modules/           ← dependencies
*.pkl                   ← ML model files
*adminsdk*.json         ← Firebase credentials
__pycache__/            ← Python cache
dist/ build/ out/       ← build files
.DS_Store               ← Mac OS files
```

**Rule:** `.gitignore` khud push hoti hai — safe hai ✅
**Rule:** `.env.example` push hoti hai — ignore mat karo ✅

---

## 5. GitHub Pages — Free Hosting (HTML/CSS/JS)

```
Repo → Settings → Pages → Branch: main → Save
```

Live link:
`https://mantrariziya.github.io/repo-name`

---

## 6. Quick Reference

| Kaam | Command |
|------|---------|
| Initialize | `git init` |
| Sab add karo | `git add .` |
| Commit | `git commit -m "message"` |
| Push | `git push origin main` |
| Status | `git status` |
| History | `git log --oneline` |
| Nai branch | `git checkout -b branch-name` |
| Branch switch | `git checkout main` |
| Remote add | `git remote add origin URL` |
| Remote dekho | `git remote -v` |
| Pull karo | `git pull origin main` |

---

## 7. Amazon Q — New Chat Mein Kaam Karna

Jab bhi naya Amazon Q chat kholo, pehle yeh bolo:

```
Mera naam Mantra Riziya hai. Mere GitHub details:
- Username: mantrariziya
- LinkedIn: mantra-riziya-7aa1752b6
- Email: riziyamantra@gmail.com

Aaj [PROJECT NAME] pe kaam karna hai.
Project folder: [/path/to/project]

@workspace
```

Isse Amazon Q ko context mil jaata hai aur woh sahi details use karta hai.

---

## 8. Common Errors aur Fix

| Error | Fix |
|-------|-----|
| `remote origin already exists` | `git remote remove origin` phir dobara add karo |
| `failed to push — non-fast-forward` | `git pull origin main --rebase` phir push karo |
| `src refspec main does not match` | Pehle commit karo: `git commit -m "init"` |
| `Permission denied (publickey)` | HTTPS use karo, SSH nahi |
| Large file error | `.gitignore` mein add karo, `git rm --cached filename` |

---

*Guide by Amazon Q — Mantra Riziya — 2025*
