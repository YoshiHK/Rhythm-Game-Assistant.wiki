
# 🎮 Rhythm Game Assistant (RGA) Wiki

Welcome to the official knowledge base for RGA.

RGA is a **deterministic, multi-phase recommendation platform** designed to help rhythm game players improve with personalized, explainable guidance.

---

## 🚀 Start Here

New to RGA? Start with these:

- 👉 [[Overview]]
- 👉 [[How-It-Works]]
- 👉 [[API-Usage]]
- 👉 [[Supported-Games]]

---

## 🧠 System Overview

Understand how the system is structured:

- 👉 [[Architecture-Model]]
- 👉 [[Deterministic-Guarantees]]

📌 For full architectural rules, see `/doc/ARCHITECTURE.md`

---

## 🔌 Integration

Learn how to connect RGA with your app:

- 👉 [[API-Usage]]
- 👉 [[Supported-Games]]

📌 The API entrypoint is:

```
POST /api/v1/recommend
```

---

## ⚙️ Advanced Topics

Dive deeper into system behavior and governance:

- 👉 [[Learning-Loop]]
- 👉 [[Observability]]
- 👉 [[Design-Philosophy]]

---

## 🎯 What You Can Do with RGA

- 🎤 Get actionable gameplay tips
- 🎯 Receive song-level recommendations
- 🎮 Discover new games across ecosystems
- 🧠 Benefit from personalized suggestions
- 🌍 Get localized results in multiple languages

---

## ⚖️ System vs API (Important)

RGA is composed of two layers:

### ✅ API (Phase 6)
- Handles requests, authentication, routing
- Does NOT implement recommendation logic

### ✅ System (Phases 1–7)
- Executes analysis, personalization, localization, and ranking
- Enforces deterministic and explainable behavior

👉 The API orchestrates the system — it does not replace it.

---

## 🧭 Design Philosophy

RGA is built on:

- ✅ Determinism over randomness
- ✅ Phase isolation over coupling
- ✅ Explainability over black-box models
- ✅ Long-term evolution without breaking behavior

---

## 📌 Documentation Layering

| Location | Purpose |
|--------|--------|
| README | Product + platform overview |
| Wiki | User-facing knowledge & guides |
| `/doc` | Authoritative architecture & contracts |

---

✅ This Wiki is designed for **clarity and usability**  
✅ The `/doc` folder remains **design-authoritative**

