# Study Plan — Divyanshu Sharma
**Date:** 2026-06-04
**Horizon:** 4 weeks
**Daily budget:** 1–3 hours (full-time available, but plan is scoped conservatively to stay completable)
**Goal:** Job-ready for top-5 n8n automation roles by Week 2; unlock higher-rate contracts by Week 4

---

## Reality check before we start

This plan is built on what you actually know, not what the resume says.
Your one genuine edge right now is **N8N [S] from real production work at CarCID**.
Every week below is designed to protect and extend that edge.
Skills rated N (TypeScript, React, FastAPI, etc.) are not touched in this plan — they are time-sinks for someone targeting automation roles.

---

## Week-by-week overview

| Week | Theme | Milestone unlocked |
|------|-------|-------------------|
| Week 1 (Days 1–7) | Portfolio + Upwork live | analytos.ai application Day 3; Mindrift application Day 6 |
| Week 2 (Days 8–14) | REST API fluency + Git working | Pavago + Synergy Effect applications |
| Week 3 (Days 15–21) | JavaScript Part 1 — language basics | Can write simple Code nodes in n8n |
| Week 4 (Days 22–28) | JavaScript Part 2 — async + n8n Code nodes | Can take on complex n8n contracts; raise Upwork rate |

---

## WEEK 1 — Days 1–7: Portfolio Documentation + Upwork Live

**Hours per day:** 2–3 hrs
**Theme:** Convert your existing CarCID work into visible proof. No new skills needed this week — just packaging what you already built.

---

### Day 1 — Upwork profile live (2 hrs)

**Why this day matters:** Upwork has no interview, no gatekeeping. A live profile with 3 bids sent starts the clock on earning reviews. Do this before anything else.

**Tasks:**
1. Create Upwork account at https://www.upwork.com
2. Headline (copy-paste this):
   `N8N Automation Developer | AI Workflow Specialist | LLM Pipeline Builder`
3. Overview section — write 3 paragraphs:
   - Para 1: What you build (n8n workflows, AI-powered pipelines, LLM integrations)
   - Para 2: What you built at CarCID (Reddit + Google Review sentiment pipeline using DeepSeek NLP + auto-reply generation — be specific, use numbers if you have them)
   - Para 3: What clients should hire you for (automating repetitive business processes, integrating AI APIs, building webhook-based triggers)
4. Skills to add: n8n, Workflow Automation, REST API Integration, Prompt Engineering, Python, AI/LLM Integration
5. Send first 3 proposals to small fixed-price n8n gigs ($50–$150 range). Search Upwork for "n8n automation" and filter by fixed-price, recently posted.

**Resource:** [Upwork n8n jobs board](https://www.upwork.com/freelance-jobs/n8n/) — browse to understand what clients are asking for. Read 10 job descriptions to tune your profile language.

**Do NOT apply yet to full-time roles. Upwork micro-gigs only on Day 1.**

---

### Days 2–3 — Portfolio: CarCID case study (3 hrs each day)

**Why this matters:** Every top-5 job in your target list — Mindrift, Pavago, Synergy Effect, analytos.ai — implicitly requires proof of work. "I built it at CarCID" without any document or export is not proof; it is just a claim.

**Day 2 tasks:**
1. Open your n8n instance (CarCID or personal). Export 2–3 workflows as JSON.
   - How to export: In n8n editor, click the three-dot menu (top right) → Download → saves as `.json`
   - Reference: [n8n export/import docs](https://docs.n8n.io/workflows/export-import/)
   - If the actual CarCID workflows are not accessible, recreate a sanitized version from memory — the pattern matters more than the exact credentials.
2. Create a new public GitHub repo: `github.com/Div3028/n8n-automation-portfolio`
3. Folder structure to create:
   ```
   n8n-automation-portfolio/
     workflows/
       carcid-review-sentiment-pipeline.json
       carcid-auto-reply-generator.json
     case-studies/
       01-review-sentiment-analysis.md
     README.md
   ```

**Day 3 tasks:**
1. Write `01-review-sentiment-analysis.md` — the CarCID case study. Template:
   ```
   ## Problem
   CarCID needed to monitor and respond to customer reviews on Google and Reddit
   at scale without manual effort.

   ## What I built
   An n8n pipeline that: (1) fetched new reviews on a schedule, (2) ran them
   through DeepSeek NLP for sentiment classification (positive/negative/neutral),
   (3) auto-generated reply drafts using a prompt template, (4) posted approved
   replies or flagged negative ones for human review.

   ## Tech used
   n8n (HTTP Request node, Code node, Schedule trigger), DeepSeek API,
   Google My Business API / Reddit API, JSON data transformation

   ## Result
   [Add any number you remember: reviews processed per day, time saved,
   response rate, etc. Even "processed ~50 reviews/day" is enough.]
   ```
2. Write the `README.md` for the repo — 5–8 sentences describing who you are, what these workflows do, and how to import the JSONs.
3. Apply to **analytos.ai** via [Wellfound](https://wellfound.com/jobs/3530979-automation-engineer-n8n-workflow-automation). Link the GitHub repo in your application. Keep the cover note to 3 sentences: what you built, where, and why you fit.

---

### Days 4–5 — Portfolio: second workflow + README polish (2 hrs each day)

**Day 4:**
1. Export or recreate a second workflow (even a simple personal one: a webhook that sends a Telegram/Slack message, or a scheduled data-pull). The goal is to show range, not perfection.
2. Write a short README for this second workflow inside the `workflows/` folder.

**Day 5:**
1. Polish the main repo README. Add screenshots of at least one workflow's canvas (screenshot the n8n editor, crop out any credentials/API keys).
2. Verify the repo looks clean on GitHub mobile — recruiters often check on phone.
3. Send 2 more Upwork proposals (cumulative: 5 proposals sent by end of Day 5).

---

### Days 6–7 — Apply to Mindrift + first Upwork follow-up (2 hrs each day)

**Day 6:**
1. Apply to Mindrift via [Remotive listing](https://remotive.com/remote/jobs/software-development/freelance-n8n-workflow-developer-ai-trainer-4371432) or [Himalayas](https://himalayas.app/companies/mindrift/jobs/low-code-automation-engineer-freelance-ai-trainer-2529057458).
2. Cover note angle for Mindrift: You have production n8n workflows, you understand LLM output quality (you used DeepSeek NLP in production), and you can evaluate whether an AI-generated workflow is correct because you've built them from scratch yourself.
3. Attach/link the GitHub portfolio repo.

**Day 7 (rest + light prep):**
1. Review any Upwork replies received. Respond within 2 hours when someone messages — speed of response is a ranking signal on Upwork.
2. Read 5 n8n workflow templates from [n8n.io/workflows](https://n8n.io/workflows/) — focus on HTTP Request node examples and AI agent workflows. This is reconnaissance, not study. Takes 30 minutes.

**Week 1 exit milestone:** Portfolio repo live on GitHub. analytos.ai application sent. Mindrift application sent. 5+ Upwork proposals sent.

---

## WEEK 2 — Days 8–14: REST API Fluency + Git to Working Level

**Hours per day:** 2 hrs
**Theme:** Two foundational gaps that every remaining target job tests. REST API and Git together take 7 days at 2 hrs/day. Both will click faster because you already know how n8n's HTTP Request node works — you just need to understand WHY it works.

---

### REST API (Days 8–11, 2 hrs/day)

**The actual goal:** Understand HTTP well enough to (a) call any API from n8n's HTTP node without copy-pasting blindly and (b) answer "explain how REST APIs work" in an interview without freezing.

**Day 8 — Concepts (1 hr reading + 1 hr hands-on):**

Resource: [Postman Academy — API Fundamentals Student Expert path](https://academy.postman.com/path/postman-api-fundamentals-student-expert) — Free, self-paced, gives a certificate. Start here.

Cover today:
- What is a REST API (client-server, stateless, resources)
- HTTP verbs: GET, POST, PUT, PATCH, DELETE — what each one does and when to use it
- HTTP headers: Content-Type, Authorization, Accept
- Status codes: 200, 201, 400, 401, 403, 404, 500

**Day 9 — Postman hands-on (2 hrs):**

1. Download Postman desktop app (free): https://www.postman.com/downloads/
2. Call the OpenWeatherMap API (free key, no credit card):
   - Sign up at https://openweathermap.org/api → get API key
   - Make a GET request: `https://api.openweathermap.org/data/2.5/weather?q=Delhi&appid=YOUR_KEY`
   - Read the JSON response — identify the fields
3. Try a POST request using a test API: https://jsonplaceholder.typicode.com/posts (no auth needed, safe to experiment)
4. Add an Authorization header: Bearer token style. Use any dummy token and observe the 401 response.

**Day 10 — n8n HTTP node (2 hrs):**

Resources:
- [n8n HTTP Request node docs](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/)
- YouTube: ["How to Connect REST API in n8n | HTTP Request Tutorial"](https://www.youtube.com/watch?v=s9ZuiqZCW0g) — 2026 tutorial, beginner-friendly
- YouTube: ["n8n HTTP Request Node Made Simple"](https://www.youtube.com/watch?v=tKwvqgVEBOU) — 10 minutes

Exercise: Build a new n8n workflow that calls the OpenWeatherMap API via the HTTP Request node and sends the result to a Telegram message or a Google Sheet. This is a portfolio-worthy mini-workflow. Export it as JSON and add it to your GitHub repo.

**Day 11 — Auth patterns (2 hrs):**

Cover:
- API Key auth (query param vs header)
- Bearer token / OAuth 2.0 concept (you do not need to implement OAuth — just understand the flow)
- Basic Auth (username:password base64 encoded)

Practice: In Postman, set up a collection with a Bearer token environment variable. Switch between environments. This is exactly the pattern Pavago and Synergy Effect will test in their live assessments.

---

### Git (Days 12–14, 2 hrs/day)

**The actual goal:** init, add, commit, push, branch, merge — fluent, no Googling needed. Nothing more than this for now.

**Day 12 — Core commands (2 hrs):**

Resource: [Git & GitHub Crash Course for Beginners [2026] — freeCodeCamp YouTube](https://www.youtube.com/watch?v=mAFoROnOfHs) — Free, updated 2026. Watch at 1.25x speed. Stop after branching section.

Commands to drill today (practice in a test folder, not your portfolio repo):
```
git init
git status
git add .
git commit -m "meaningful message"
git log --oneline
```

**Day 13 — Remote + branching (2 hrs):**

Commands to drill:
```
git remote add origin <url>
git push origin main
git pull origin main
git branch feature-name
git checkout feature-name
git merge feature-name
```

Exercise: Create a throwaway GitHub repo called `git-practice`. Push 3 commits. Create a branch, add a file, merge it back. Delete the branch. This takes 45 minutes maximum.

**Day 14 — Apply to Pavago + Synergy Effect (2 hrs):**

1. Apply to Pavago via [Remotive](https://remotive.com/remote/jobs/artificial-intelligence/ai-automation-specialist-4433631) or [Workable](https://apply.workable.com/pavago/j/7D3FB3F4F0).
   - Note: Pavago does a live build assessment. You will be asked to build a multi-step n8n workflow in under 30 minutes. Before submitting, practice building one complete workflow from scratch — do not start from a template. Time yourself.
2. Apply to Synergy Effect by emailing info@s-e.lt. Subject line: "Application — AI Automation Engineer / n8n Developer". Reference the n8n Community post. Be honest about JavaScript: "Actively learning JS for custom Code nodes; current n8n work is native-node-only."
3. Send 3 more Upwork proposals. By now you have context from Week 1 responses — adjust your proposal template based on what got replies.

**Week 2 exit milestone:** REST API concepts solid enough to explain in an interview. Git commands fluent. Pavago + Synergy Effect applications sent. Upwork: 8+ proposals total.

---

## WEEK 3 — Days 15–21: JavaScript Part 1 (Language Basics)

**Hours per day:** 1.5–2 hrs
**Theme:** JavaScript is a blocker for custom Code nodes in n8n, which are required for data transformation tasks in complex contracts. You already know Python — JS syntax will feel familiar in 80% of cases. Focus only on the subset that n8n Code nodes actually use.

**Primary resource (all of Week 3 + Week 4):**
[The Modern JavaScript Tutorial — javascript.info](https://javascript.info/)
Free, comprehensive, well-structured. Cover only Part 1 (The JavaScript Language). Skip browser-specific chapters.

**Backup/parallel resource:**
[freeCodeCamp JavaScript Algorithms and Data Structures](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures) — Free certification, browser-based exercises. Use for practice problems, not as primary reading.

---

**Day 15 — Variables, types, operators (1.5 hrs):**
- javascript.info: "An Introduction" section → "Variables" → "Data Types" → "Basic operators"
- Python analogy: `let`/`const` = Python variable assignment. `const` = effectively a constant. `let` = reassignable.
- Practice: Open browser DevTools console (F12 → Console tab). Write and run 10 small expressions. No setup needed.

**Day 16 — Functions (1.5 hrs):**
- javascript.info: "Functions" → "Function expressions" → "Arrow functions"
- Key difference from Python: arrow functions (`=>`) are the standard in modern JS. `function` keyword also works.
- Practice: Write 5 functions — one that takes a string and returns it uppercased, one that filters an array, one that maps over an array. These are the exact patterns used in n8n Code nodes.

**Day 17 — Objects and arrays (2 hrs):**
- javascript.info: "Objects" → "Arrays" → "Array methods"
- This is the most important day for n8n. Every n8n Code node receives `$input.all()` which is an array of objects. You need to be fluent with:
  - `array.map()`
  - `array.filter()`
  - `array.forEach()`
  - `object.key` and `object['key']` access
  - Destructuring: `const { name, email } = item`
- Practice: Write a function that takes an array of objects `[{name: "...", score: 5}, ...]` and returns only items where `score > 3`, with the name uppercased. This is a real n8n Code node task.

**Day 18 — JSON and string handling (1.5 hrs):**
- javascript.info: "JSON methods, toJSON"
- `JSON.parse()` and `JSON.stringify()` — critical for n8n HTTP node response handling
- String methods: `.split()`, `.trim()`, `.includes()`, `.replace()`, `.toLowerCase()`
- Practice: Take the OpenWeatherMap JSON response from Week 2 and write a JS function that extracts just the city name, temperature, and description into a clean object.

**Day 19 — Error handling basics (1.5 hrs):**
- javascript.info: "Error handling, try...catch"
- In n8n Code nodes, unhandled errors crash the entire workflow. Wrapping risky operations in try/catch is essential.
- Practice: Write a function that tries to parse a JSON string, catches any parse errors, and returns a default object if parsing fails.

**Day 20 — First n8n Code node (2 hrs):**

Resource: [n8n Code node documentation](https://docs.n8n.io/code/code-node/)

Exercise: Build an n8n workflow:
1. Trigger: Manual trigger
2. Node 1: HTTP Request to fetch 5 posts from `https://jsonplaceholder.typicode.com/posts?_limit=5`
3. Node 2: Code node — filter posts where `userId === 1` and extract only `title` and `body` fields
4. Node 3: Set node — format the output as a clean list

Export this workflow as JSON. Add it to your GitHub portfolio under `workflows/`. This is your first honest JavaScript proof-of-skill.

**Day 21 — Review + Upwork check-in (1.5 hrs):**
- Review Days 15–20 concepts. Re-do any exercise that felt uncertain.
- Check Upwork inbox. Respond to any messages.
- If you have received even one Upwork contract by now: prioritize completing it well. A single 5-star review is worth more than any certification.

**Week 3 exit milestone:** Can write basic JS functions without looking up syntax. Can use `map`, `filter`, `forEach` on arrays of objects. First n8n Code node exercise complete and in GitHub repo.

---

## WEEK 4 — Days 22–28: JavaScript Part 2 (Async + Real n8n Code Nodes)

**Hours per day:** 2 hrs
**Theme:** Async/await is what separates "n8n user" from "n8n developer". Most advanced n8n Code node use cases (calling external APIs from inside a Code node, chaining async operations) require this. This week makes you hireable at higher rates.

---

**Day 22 — Promises and async/await (2 hrs):**
- javascript.info: "Promises, async/await" chapter
- Python analogy: async/await in JS works almost identically to Python's asyncio. `await` pauses the function until the promise resolves — same mental model as `await` in Python async functions.
- Key patterns to understand:
  ```javascript
  // Promise chain
  fetch(url).then(res => res.json()).then(data => console.log(data))

  // Async/await equivalent (this is what n8n Code nodes prefer)
  const res = await fetch(url);
  const data = await res.json();
  ```

**Day 23 — Fetch API and HTTP calls from JS (2 hrs):**
- javascript.info: "Fetch" chapter
- In n8n Code nodes you can use `$http.request()` (n8n's built-in) or the native `fetch`. Practice both.
- Exercise: Write a Code node that fetches weather data for a city passed as an input parameter and returns the temperature. This is a real freelance task.
- Resource: [n8n Code node cookbook](https://docs.n8n.io/code/cookbook/) — real examples from the n8n team

**Day 24 — n8n-specific patterns (2 hrs):**
- Study how n8n Code nodes receive and return data:
  - Input: `$input.all()` returns array of items, each item has `.json` and `.binary` properties
  - Output: must return an array of objects with `.json` property
  - Example: `return items.map(item => ({ json: { processed: item.json.value * 2 } }))`
- Read: [n8n Code node examples](https://docs.n8n.io/code/cookbook/builtin/output-to-next-node/)
- Exercise: Build a Code node that takes a list of names from the previous node and returns them with a greeting message, plus filters out any empty strings.

**Day 25 — Build portfolio project 2 (2 hrs):**

**Project: Lead enrichment mini-automation**
Build a complete n8n workflow:
1. Webhook trigger receives a POST with `{name, email, company}`
2. HTTP Request node: look up company info from an API (use Clearbit's free tier or a similar service — or mock the response with a Set node if no API key available)
3. Code node: merge the webhook data with the company data, clean/normalize fields
4. Output: send a Slack/Telegram message or write to a Google Sheet

This is the exact type of workflow Pavago asks candidates to build in their live assessment. Documenting it as a case study in your GitHub repo directly demonstrates the Pavago job requirement.

**Day 26 — Portfolio update + case study write-up (2 hrs):**
1. Export the Day 25 workflow as JSON. Add to GitHub repo.
2. Write a `02-lead-enrichment-workflow.md` case study using the same template as Week 1.
3. Update the main README with both case studies listed.
4. Add a "Skills demonstrated" section to the README: n8n, HTTP Request, Webhook trigger, Code node (JavaScript), JSON transformation, API integration.

**Day 27 — Make/Zapier orientation (1.5 hrs):**
- This is reconnaissance only — do NOT start a new course.
- Sign up for Make (formerly Integromat) free tier: https://www.make.com — 1,000 operations/month free
- Build one 2-step workflow in Make that does the same thing as one of your n8n workflows. The goal is to say "I have used Make" truthfully in applications for Pavago (which lists Make as acceptable).
- You do not need to become proficient — just enough to not be frozen if asked about it.

**Day 28 — Review + next 30-day plan (1 hr):**
- Audit your Upwork profile based on 4 weeks of feedback. Update the overview with any new keywords that appeared in job descriptions you read.
- Count proposals sent and responses received. Adjust bidding strategy.
- Decide the next 30-day focus based on what responses you have received from applications.

**Week 4 exit milestone:** Can write async/await JS. Can build n8n workflows that use Code nodes for real data transformation. Second portfolio project live on GitHub. Have used Make at least once.

---

## Curated Resources (verified, mostly free)

### N8N Portfolio

| Resource | Link | Why | Est. time |
|----------|------|-----|-----------|
| n8n Export/Import Docs | [docs.n8n.io/workflows/export-import](https://docs.n8n.io/workflows/export-import/) | Official guide to export workflows as JSON | 15 min |
| n8n Workflow Templates (9,800+) | [n8n.io/workflows](https://n8n.io/workflows/) | Inspect how other people structure and document workflows | Ongoing |
| awesome-n8n-templates GitHub | [github.com/enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates) | 280+ free workflow examples to study | Ongoing |

### REST API

| Resource | Link | Why | Est. time |
|----------|------|-----|-----------|
| Postman API Fundamentals (Free cert) | [academy.postman.com](https://academy.postman.com/path/postman-api-fundamentals-student-expert) | Official Postman certification path, free | 4–6 hrs |
| n8n HTTP Request Node Docs | [docs.n8n.io/.../httprequest](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/) | Official reference for HTTP node params | 30 min |
| n8n HTTP Tutorial (YouTube, 2026) | [youtube.com/watch?v=s9ZuiqZCW0g](https://www.youtube.com/watch?v=s9ZuiqZCW0g) | Beginner walkthrough, published March 2026 | 20 min |
| n8n HTTP Node Made Simple (YouTube) | [youtube.com/watch?v=tKwvqgVEBOU](https://www.youtube.com/watch?v=tKwvqgVEBOU) | Practical 10-min demo | 10 min |
| n8n HTTP Node Cookbook | [docs.n8n.io/code/cookbook/http-node](https://docs.n8n.io/code/cookbook/http-node/) | Real examples with auth patterns | 1 hr |

### Git

| Resource | Link | Why | Est. time |
|----------|------|-----|-----------|
| Git & GitHub Crash Course [2026] — freeCodeCamp | [youtube.com/watch?v=mAFoROnOfHs](https://www.youtube.com/watch?v=mAFoROnOfHs) | Updated 2026, beginner-to-branch in one video | 2–3 hrs |
| Learn Git Fundamentals — freeCodeCamp article | [freecodecamp.org/news/learn-git-basics](https://www.freecodecamp.org/news/learn-git-basics/) | Written reference to revisit commands | 1 hr |

### JavaScript

| Resource | Link | Why | Est. time | Cost |
|----------|------|-----|-----------|------|
| The Modern JavaScript Tutorial | [javascript.info](https://javascript.info/) | Best free JS resource. Covers exactly what n8n Code nodes need. Use Part 1 only. | 15–20 hrs total | Free |
| MDN JavaScript Guide | [developer.mozilla.org/en-US/docs/Web/JavaScript/Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide) | Reference documentation — use when you need to look something up | As needed | Free |
| freeCodeCamp JS Algorithms cert | [freecodecamp.org/learn/javascript-algorithms-and-data-structures](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures) | Practice exercises (use alongside javascript.info, not instead of) | 10–15 hrs | Free |
| n8n Code Node Docs | [docs.n8n.io/code/code-node](https://docs.n8n.io/code/code-node/) | n8n-specific JS patterns and built-in variables | 1 hr | Free |
| n8n Code Node Cookbook | [docs.n8n.io/code/cookbook](https://docs.n8n.io/code/cookbook/) | Real production patterns from n8n team | 2 hrs | Free |

---

## Proof-of-Skill Projects (GitHub portfolio targets)

### Project 1 — CarCID Review Sentiment Pipeline (Week 1)
**Repo:** `github.com/Div3028/n8n-automation-portfolio`
**What it proves:** Production n8n experience, LLM API integration, webhook/schedule triggers, JSON data handling
**Resume bullet:**
> Built an n8n pipeline at CarCID that automated sentiment analysis of Google and Reddit reviews using DeepSeek NLP, processing [X] reviews/day and generating auto-reply drafts — reducing manual review time by [Y]%.

**Required contents:**
- Exported workflow JSON (sanitized — no real API keys)
- Screenshot of the workflow canvas
- 200-word case study explaining problem, solution, and result
- README explaining how to import and configure the workflow

---

### Project 2 — Lead Enrichment Automation (Week 4, Day 25)
**Repo:** Same repo, new folder `workflows/lead-enrichment/`
**What it proves:** Webhook triggers, HTTP Request node with auth, JavaScript Code node for data transformation, multi-step workflow design
**Resume bullet:**
> Built an n8n lead enrichment workflow that receives webhook POST data, enriches it via external API, transforms and normalizes fields using a JavaScript Code node, and routes output to CRM/notification channel.

**Required contents:**
- Exported workflow JSON
- README explaining the workflow and how to configure API credentials
- 150-word case study

---

## Fast-track tips

### What to skip for now (and why)
- **Make/Zapier deep-dive**: One orientation session in Week 4 is enough. Deep-diving costs 2 weeks and does not meaningfully improve your n8n job prospects.
- **TypeScript, React, Next.js**: All N-rated. Do not touch until you have 3+ months of JS confidence. Claiming these skills in applications will get you a coding screen you will fail.
- **Data Science / ML track**: Python [P] and Pandas [P] are not strong enough for remote data analyst roles yet. This is a 3–6 month track. Do not split focus now.
- **Power BI / Tableau**: These are T-rated and irrelevant to the automation jobs you are targeting in the next 30 days.
- **DSA / algorithms for JS**: The freeCodeCamp JS cert has algorithms sections. Skip them for now. N8N Code nodes do not require sorting algorithms or binary trees.

### What you cannot fake (be honest in interviews)
- **JavaScript level**: You are learning from zero. Say "I am actively learning JavaScript for Code nodes; my current n8n work uses native nodes." Do not claim JS proficiency. Pavago and Synergy Effect will test it.
- **Years of experience**: CarCID was ~1 year. Proper requires 3+ years — do not apply there now. Be honest about tenure; frame it as "production experience at a fast-paced startup."
- **Make/Zapier**: Until you have completed Week 4 Day 27, say "n8n is my primary tool; I am learning Make." Do not say "experienced with Make."

### Interview prep for target roles

**For analytos.ai (India remote, lowest friction):**
- Expect: Tell me about a workflow you built. Walk me through your n8n setup at CarCID.
- Prepare: Practice explaining the CarCID sentiment pipeline out loud in 3 minutes. Start with the business problem, then the solution, then the result. Do not start with tech.

**For Mindrift (freelance AI trainer):**
- Expect: They may send a sample n8n workflow and ask you to review it for correctness or quality.
- Prepare: Look at 10–15 workflow templates on n8n.io/workflows. For each one, ask yourself: "What would go wrong with this? What is missing?" This is the skill Mindrift needs.

**For Pavago (live build assessment):**
- Expect: "Build a workflow that does X in 30 minutes." X will be something like: receive a webhook, call an API, send a Slack message.
- Prepare: Practice 3 timed builds from scratch. No templates. 25-minute limit per practice. This is the single most important interview prep action for Pavago.

**For Synergy Effect (project-based, email application):**
- Expect: Email exchange, then possibly a brief call. They are a 20-year firm — they value directness.
- Prepare: Your email should lead with the CarCID production context, link the GitHub portfolio, state your JS learning status honestly, and propose starting with a small trial project.

### Upwork bidding strategy
- Week 1: Bid on 5 small fixed-price gigs ($50–$150). Your proposals should be short — 3 sentences max. State what you will deliver, cite CarCID as evidence, and give a timeline.
- Week 2: If no responses, read the top 10 job descriptions again and rewrite your profile overview using the exact keywords clients use.
- Week 3+: Once you have 1 completed contract and 1 review, apply to hourly gigs ($15–25/hr). The first review unlocks almost all other clients.
- Do NOT underbid to zero. $5 gigs attract problem clients. Minimum $50 fixed or $10/hr.

---

## Application schedule summary

| Day | Action |
|-----|--------|
| Day 1 | Upwork profile live + 3 proposals sent |
| Day 3 | analytos.ai application sent (with GitHub portfolio link) |
| Day 6 | Mindrift application sent |
| Day 14 | Pavago application sent + Synergy Effect email sent |
| Week 3–4 | Upwork: 2 new proposals per week; follow up on pending applications |
| Week 4 | AutomateX (LinkedIn) + Hire Feed (LinkedIn) applications if top-5 produce no responses |

---

*Plan built from: config/skill-self-rating.md, output/analysis/skill-gap-2026-06-04.md, output/jobs/jobs-2026-06-04.md. All resource links verified June 2026.*
