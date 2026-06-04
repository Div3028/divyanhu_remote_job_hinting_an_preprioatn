# 🚀 Remote Job Hunting & Prep — Personal AI Agent System

Ek personalized multi-agent system jo aapko **remote job / freelance / internship**
dilane me madad karta hai. Claude Code ke andar chalta hai — koi extra install nahi.

**Goal & priority:** US Remote → Other Remote → Freelance → Internship → India MNC,
sab aapke **real skills** ke hisaab se.

---

## 🤖 3 Agents (kaam batay hue hain)
| Agent | Kaam |
|-------|------|
| **job-scout** | Platforms se authentic live jobs laata hai (web search + APIs) |
| **resume-analyzer** | Resume/LinkedIn/course padh ke batata hai *kya aata hai, kya nahi* |
| **study-planner** | Gap ke liye fast study path + resources + projects banata hai |

---

## 📁 Folder structure
```
config/
  preferences.md          ← YAHAN apni pasand bharo (sabse pehle!)
  secrets.local.example.md ← API keys ke liye (optional)
my-data/
  resumes/                ← apne saare resume daalo
  linkedin/               ← LinkedIn PDF / detail
  courses/                ← jo course kiye
  business-shiva-electrical/ ← apne business ki detail
  github/                 ← GitHub (3028) + projects
output/
  jobs/                   ← mili hui jobs (auto-generate)
  analysis/               ← skill-gap report (auto-generate)
  study-plans/            ← study roadmap (auto-generate)
.claude/agents/           ← 3 agents ki definition
```

---

## ▶️ Kaise use karein (3 step)

### Step 0 — Apna data bharo (ek hi baar)
1. `config/preferences.md` edit karo — goal, role, skills, pay.
2. `my-data/` ke har folder me apni files/detail daalo (har folder me README bata raha hai kya daalna hai).

### Step 1 — Jobs dhoondo
Claude Code me likho:
> "job-scout agent se meri preferences ke hisaab se remote jobs dhoondo"

→ `output/jobs/jobs-<date>.md` me ranked list aa jayegi.

### Step 2 — Apni gap analysis karwao
> "resume-analyzer se in jobs ke liye meri skill-gap analysis karo"

→ `output/analysis/skill-gap-<date>.md` — kya aata hai, kya nahi, honest verdict.

### Step 3 — Study plan lo
> "study-planner se in gaps ke liye fast study path bana do"

→ `output/study-plans/study-plan-<date>.md` — week-by-week plan + free resources + projects.

> Ya seedha bol do: **"pura flow chalao — jobs dhoondo, analyze karo, study plan banao"**
> aur main teeno agents ko sequence me chala dunga.

---

## ✅ Abhi kya pending hai (aapko karna hai)
- [ ] `config/preferences.md` bharo
- [ ] `my-data/resumes/` me resume daalo
- [ ] `my-data/linkedin/` me LinkedIn PDF daalo
- [ ] `my-data/courses/` me course detail daalo
- [ ] `my-data/business-shiva-electrical/details.md` bharo
- [ ] GitHub username (3028) verify karo

Jab ye ho jaye, mujhe bata do — main flow chala dunga. 🎯
