<div align="center">

![Return submitted. Tax & rebate calculated right.](docs/assets/hero.png)

# 🇧🇩 BD e-Tax Assistant

**File your Bangladesh personal income tax return with confidence — and find out how much tax you can actually save.**
An interview-driven AI skill, an offline tax & wealth-statement checker, a browser autofill that prepares your NBR e-return draft and stops at **Return View** for you to review — plus a **VAT, rebate & savings calculator** that shows your real cost saving in plain language.

![AY](https://img.shields.io/badge/Assessment%20Year-2026--27-006a4e)
![Portal](https://img.shields.io/badge/Portal-etaxnbr.gov.bd-2e7d32)
![Node](https://img.shields.io/badge/Node-%3E%3D18-339933)
![License](https://img.shields.io/badge/License-MIT-blue)
![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen)

</div>

---

## ✨ New in this fork: VAT, rebate & real savings

| New tool | What it does |
|---|---|
| 🧮 **VAT calculator** — [`site/savings.html`](site/savings.html) | Add or remove VAT at 15%, 10%, 7.5%, 5% or 2.4%, with sector presets (IT services 5%, non-AC restaurant 7.5%, furniture 7.5%, MS rod 5%, medicine retail 2.4%). Shows net VAT payable after input tax credit (15% rate only). |
| 💰 **Rebate optimizer** — [`site/savings.html#rebate`](site/savings.html) | Enter your taxable income and investments (DPS, life insurance, mutual funds, shares, provident fund). It tells you the **exact extra investment that gives the full rebate** — and the tax it saves. Every Tk 1,000 invested up to that point saves Tk 100 in tax, and you keep the investment. |
| 🏪 **Turnover checker** — [`site/savings.html#turnover`](site/savings.html) | Enter annual turnover: below Tk 30 lakh nothing is needed, Tk 30–50 lakh means turnover-tax enlistment at 4%, above Tk 50 lakh means VAT registration + BIN (thresholds changed January 2025 — the old Tk 3 crore limit no longer applies). |
| 💡 **7 ways to actually save** | File July–September (5% rebate, max Tk 25,000), invest the optimal amount, keep DPS within Tk 1,20,000 a year, use the salary exemption, claim every TDS credit, use approved donations, and keep Mushak 6.3 invoices to claim input VAT credit. |

Everything runs in the browser — no data leaves your computer. English and Bangla.

---

## ⚡ Start in 30 seconds: copy this prompt into Claude or ChatGPT

No install needed. Paste this into a new chat and answer its questions:

```text
Act as my Bangladesh personal income tax return assistant for Assessment Year 2026-27
(income year 1 July 2025 - 30 June 2026).

Use this open-source guide as your rulebook:
https://github.com/mkdprogramming/bd-etax-assistant
(especially skill/bd-tax-return-assistant/SKILL.md and docs/RULES_AY2026-27.md)

How to help me:
1. Ask what I want first (lowest legal tax, clean wealth statement, PSR for bank/visa/loan),
   then give me a short checklist of the documents to gather.
2. Interview me ONE question at a time: salary and other income, tax already deducted,
   investments (DPS, savings certificates, mutual funds, shares), zakat and donations,
   what I own and owe on 30 June (land, flat, vehicle, gold, furniture, electronics,
   cash, loans), family expenses, and where my money came from (gifts, inheritance,
   loans, sales, profit or loss).
3. Calculate and explain in plain language: taxable income, tax by slab, investment rebate,
   early-filing rebate, minimum tax, net tax payable, and my wealth-statement difference.
4. If my wealth statement doesn't balance, explain the likely cause. Never invent figures
   to hide a gap.
5. Give me a final summary I can type into etaxnbr.gov.bd, tab by tab.

Never ask for my password, OTP or bank account numbers. Remind me that the portal's
Tax & Payment page is the final calculation. You may answer in Bangla if I write in Bangla.
```

> 🌐 Landing page: **[bd-etax-assistant.vercel.app](https://bd-etax-assistant.vercel.app)** (English and Bangla, one-click start in Claude or ChatGPT).
>
> 💡 Want the full experience (portal autofill, offline checker, lawyer pack)? See [Quick start](#-quick-start) below.

---

## ✨ What's inside

| Part | What it does |
|---|---|
| 🧠 [`skill/`](skill/bd-tax-return-assistant) | An AI-assistant skill: interviews you, checks your past returns, explains every number, fills the portal step by step, and prepares a pack for your tax lawyer |
| 🧮 [`autofill/src/check.js`](autofill/src/check.js) | Offline estimate of your tax, rebate and wealth-statement **Difference**, with plain-language warnings |
| 🤖 [`autofill/src/fill.js`](autofill/src/fill.js) | Playwright script: you sign in, it fills the draft from your data file, saves each page, and opens **Return View**. It never pays or submits |
| 📚 [`docs/`](docs) | Rules for AY 2026-27, the wealth statement explained, portal walkthrough |
| 💰 [`site/savings.html`](site/savings.html) | **New in this fork:** VAT calculator, rebate optimizer, turnover checker and 7 real cost-saving tips (English + Bangla) |

---

## 🏛️ Official government websites

| Service | Link | Use it for |
|---|---|---|
| **e-Return** (file online) | [etaxnbr.gov.bd](https://etaxnbr.gov.bd) | Register, file, pay, download acknowledgement |
| **e-Return archive** | [archive.etaxnbr.gov.bd](https://archive.etaxnbr.gov.bd) | Returns from older assessment years |
| **Return / PSR verify** | [etaxnbr.gov.bd/#/submission-verification](https://etaxnbr.gov.bd/#/submission-verification) | Verify a return or PSR (Proof of Submission of Return) |
| **e-TIN** | [secure.incometax.gov.bd](https://secure.incometax.gov.bd/TINHome) | Register for a TIN, download TIN certificate |
| **eTaxService (help desk)** | [ticket.etaxnbr.gov.bd](https://ticket.etaxnbr.gov.bd) | Raise a ticket with the NBR support team |
| **eTDS** | [etds.gov.bd](https://etds.gov.bd/login) | Source-tax deduction and payment |
| **TRMS** | [trms.nbr.gov.bd](https://trms.nbr.gov.bd) | Find a registered tax representative |
| **NBR** | [nbr.gov.bd](https://nbr.gov.bd) | Income Tax Act 2023, SROs, circulars |

### 📸 Screenshots

| NBR landing | e-Return sign-in | Return / PSR verify |
|---|---|---|
| ![Landing](docs/screenshots/01-nbr-landing.jpg) | ![Sign-in](docs/screenshots/02-ereturn-sign-in.jpg) | ![Verify](docs/screenshots/03-return-verify-psr.jpg) |

---

## 📅 Key rules for AY 2026-27 (income year 1 Jul 2025 - 30 Jun 2026)

> Always check the portal: its **Tax & Payment** page is the final calculation. Full details in [`docs/RULES_AY2026-27.md`](docs/RULES_AY2026-27.md).

| Topic | Rule |
|---|---|
| ⏰ When to file | 1 Jul-30 Sep: **5% rebate** (max Tk 25,000) · 1 Oct-31 Dec: no extra tax · from 1 Jan: **extra tax** |
| 💸 Tax-free income | First **Tk 4,00,000** (higher for women, 65+, disabled, third gender, freedom fighters) |
| 📈 Slabs (as the portal computes) | 10% next 3 lakh · 15% next 4 lakh · then 20%, 25%, 30% |
| 💼 Salary exemption | Lower of **1/3 of salary** or **Tk 5,00,000**, covering all allowances |
| 🪙 Investment rebate | Lowest of **3% of taxable income** or **10% of eligible investment** (portal); DPS up to **Tk 1,20,000** a year; FDR does not count |
| 🤲 Approved donations | Deducted from income (e.g. As-Sunnah Foundation via banking channel, until June 2029) |
| 🏦 Bank & DPS profit | Profit from bank, DPS or FDR is income; the tax the bank deducted is a credit |
| 🧾 Minimum tax | **Tk 5,000** |
| 📄 Uploads | None. Keep your documents for audit |

### 🧾 VAT rules (2026-27)

| Topic | Rule |
|---|---|
| Standard rate | **15%** on most goods and services — the only rate with input tax credit |
| Reduced rates | **10%, 7.5%, 5%, 2.4%** for specific sectors (e.g. IT services 5%, non-AC restaurant 7.5%, medicine retail 2.4%) — no input credit |
| Registration | Annual turnover **above Tk 50 lakh** → VAT registration + BIN (changed January 2025; was Tk 3 crore) |
| Turnover tax | Turnover **Tk 30–50 lakh** → enlistment, **4% of turnover**, no input credit |
| Returns | Monthly (Mushak 9.1) |

---

## 🚀 Quick start

### 1) Use the AI skill
Add [`skill/bd-tax-return-assistant`](skill/bd-tax-return-assistant) as a skill in your AI assistant (zip the folder, or copy it into your skills directory). Then say: *"Help me file my tax return."*

### 2) Check your numbers offline
```bash
cd autofill
npm install
npm run check:example                           # see a sample run
cp .env.example .env
cp data/return.example.json data/return.json   # enter your REAL figures
npm run check
```

### 3) Prepare your draft on the portal
```bash
npm run setup     # one-time: installs Chromium for Playwright
npm run fill      # opens a browser; you sign in; it fills; it stops at Return View
```
Choose steps with `STEPS=` in `.env`. Review every page, then **you** click **Pay Now** → **Proceed to online return** → OTP.

### 4) Calculate VAT, rebate and savings in the browser
Open [`site/savings.html`](site/savings.html) — no install, no signup, nothing uploaded. It works offline.

---

## 🔐 Safety by design
- You sign in yourself; the scripts never read or store your password or OTP.
- `.env`, `data/return.json` and the browser profile are in `.gitignore`; they never leave your computer.
- The fill script **refuses** to click Pay Now, Proceed to online return or Submit.
- `check` explains any wealth-statement gap and its likely cause. It never invents figures to hide one.

> ⚠️ **Honest figures only.** Covering a gap with cash, assets or expenses you can't prove can lead to tax, penalties and confusion in later years. When in doubt, take [`docs/WEALTH_STATEMENT.md`](docs/WEALTH_STATEMENT.md) and the lawyer-pack template to a tax practitioner.

---

## 🗂️ Project structure
```
bd-etax-assistant/
├── skill/bd-tax-return-assistant/   AI skill (SKILL.md + references + templates)
├── autofill/
│   ├── src/check.js                 offline tax + wealth check
│   ├── src/fill.js                  portal draft autofill (Playwright)
│   ├── src/rules.js                 AY 2026-27 rates
│   ├── data/return.example.json     example data (copy → return.json)
│   └── .env.example                 settings
├── site/
│   ├── index.html                   landing page (English + Bangla)
│   └── savings.html                 VAT calculator, rebate optimizer, turnover checker (new)
├── docs/                            rules, wealth statement, portal guide, screenshots
├── CONTRIBUTING.md
└── LICENSE
```

---

## 🤝 Contributing
Rules change every budget and the portal changes often. Help keep this accurate:
- Update rates in [`autofill/src/rules.js`](autofill/src/rules.js) and [`docs/RULES_AY2026-27.md`](docs/RULES_AY2026-27.md) with a source link.
- Fix portal selectors in `fill.js` when a page changes (include a screenshot without personal data).
- Add FAQ entries to the skill from real filing questions.

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## 🔍 About this project

Bangladesh income tax calculator, VAT calculator, tax rebate calculator and NBR e-return helper for Assessment Year 2026-27. Calculate your Bangladesh income tax by slab, find your investment rebate on DPS, life insurance, mutual funds and provident fund, check VAT at 15% or reduced rates, check whether your business needs VAT registration or turnover tax, and learn how to save tax legally — file early, invest the optimal amount, claim TDS credit and input VAT credit.

বাংলাদেশ আয়কর ক্যালকুলেটর, ভ্যাট ক্যালকুলেটর, কর ছাড় (রিবেট) ক্যালকুলেটর ও এনবিআর ই-রিটার্ন সহায়ক — ২০২৬-২৭ করবর্ষ। স্ল্যাব অনুযায়ী আয়কর হিসাব করুন, DPS, জীবন বীমা, মিউচুয়াল ফান্ড ও ভবিষ্য তহবিলে বিনিয়োগের রিবেট জানুন, ১৫% বা কম হারে ভ্যাট হিসাব করুন, ব্যবসায় ভ্যাট নিবন্ধন নাকি টার্নওভার ট্যাক্স লাগবে তা যাচাই করুন, এবং আইনগতভাবে কর বাঁচানোর উপায় শিখুন।

Keywords: Bangladesh income tax, VAT calculator Bangladesh, tax rebate Bangladesh, DPS rebate, NBR e-return, AY 2026-27, turnover tax, BIN registration, tax saving Bangladesh, income tax slab, আয়কর, ভ্যাট ক্যালকুলেটর, কর ছাড়, ডিপিএস, ই-রিটার্ন।

---

## ⚖️ Disclaimer
This project is for education and personal convenience. It is not tax or legal advice and is not affiliated with the National Board of Revenue. Verify rules on official sources and consult a registered tax practitioner for your situation.

## 📄 License
[MIT](LICENSE)

---

Original project by [shamsbd71](https://github.com/shamsbd71/bd-etax-assistant). VAT, rebate & savings tools added in this fork by [Md Muktadir Rahman](https://github.com/mkdprogramming) — questions? [WhatsApp +880 1748-427330](https://wa.me/8801748427330).
