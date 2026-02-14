<div align="center">

# 📋 Software Requirements Specification (SRS)

### AI-Powered Public Access Infrastructure for Bharat

### Jan Sahayak AI — Offline-First Local Language Scheme & Skill Navigator

[![Document](https://img.shields.io/badge/Document-SRS_v2.0-FF9933?style=for-the-badge)](.) [![Status](https://img.shields.io/badge/Status-Approved-10B981?style=for-the-badge)](.) [![Priority](https://img.shields.io/badge/Priority-High-EF4444?style=for-the-badge)](.)

</div>

---

## 📑 Table of Contents

1. [Introduction](#-1-introduction)
2. [Overall Description](#-2-overall-description)
3. [Functional Requirements](#-3-functional-requirements)
4. [Non-Functional Requirements](#-4-non-functional-requirements)
5. [System Interfaces](#-5-system-interfaces)
6. [Data Requirements](#-6-data-requirements)
7. [User Stories & Use Cases](#-7-user-stories--use-cases)
8. [Acceptance Criteria](#-8-acceptance-criteria)
9. [Dependencies & Constraints](#-9-dependencies--constraints)
10. [Glossary](#-10-glossary)

---

## 📌 1. Introduction

### 1.1 Purpose

This document specifies the functional and non-functional requirements for **Jan Sahayak AI** — an AI-powered, voice-first, multilingual platform that helps Indian citizens (especially rural, low-literacy users) discover, understand, and apply for government schemes, skill programs, loans, and scholarships.

### 1.2 Scope

| ✅ IN SCOPE | ❌ OUT OF SCOPE |
|-------------|----------------|
| Voice-first AI interaction | Actual govt API integration |
| Eligibility scoring (0-100%) | Real Aadhaar verification |
| Document gap detection | Payment processing |
| Auto form fill + PDF | Legal/compliance certification |
| Trust & fraud alerts | Full 700+ scheme database (demo uses 15+) |
| Offline-first PWA | |
| Community mode | |
| Impact dashboard | |
| Hindi + English support | |

### 1.3 Intended Audience

| Audience | Purpose |
|----------|---------|
| **Hackathon Judges** | Evaluate technical depth & impact |
| **Developers** | Implement the system |
| **NGOs / CSCs** | Understand deployment model |
| **Policy Makers** | See data intelligence potential |

### 1.4 Definitions & Acronyms

| Term | Definition |
|------|-----------|
| STT | Speech-to-Text |
| TTS | Text-to-Speech |
| NLU | Natural Language Understanding |
| RAG | Retrieval-Augmented Generation |
| PWA | Progressive Web Application |
| CSC | Common Service Center |
| PMKVY | Pradhan Mantri Kaushal Vikas Yojana |

---

## 🌐 2. Overall Description

### 2.1 Product Perspective

```
  ┌─────────────┐     ┌──────────────┐     ┌──────────────────────┐
  │ 800M+ Indian│     │  Jan Sahayak │     │  700+ Govt Schemes   │
  │ Citizens    │◄───▶│  AI Platform │◄───▶│  (Central + State)   │
  │ Rural 70%   │     │  Voice AI    │     │  Skills, Loans,      │
  │ Urban 30%   │     │  Eligibility │     │  Scholarships,       │
  └─────────────┘     │  Doc Gaps    │     │  Farmer, Housing,    │
                      │  Form Fill   │     │  Insurance           │
                      └──────┬───────┘     └──────────────────────┘
                             │
                             ▼
                   ┌──────────────────┐
                   │  NGOs / Policy   │
                   │  Officers        │
                   │  (Impact Data)   │
                   └──────────────────┘
```

### 2.2 User Classes

| User Class | Profile | Needs | Device |
|-----------|---------|-------|--------|
| 👤 **Primary — Rural Citizen** | Low digital literacy, Hindi/regional language, limited internet | Scheme discovery, document guidance, form help | Basic Android (2G/3G) |
| 👩‍💼 **Secondary — CSC/NGO Operator** | Digitally literate, helps citizens, processes multiple users/day | Batch processing, printable summaries, dashboard | Laptop / tablet |
| 📊 **Tertiary — Policy Officer** | Needs aggregate data, tracks demand & regional patterns | Scheme demand, document blockers, regional trends | Desktop / laptop |
| 🤝 **Quaternary — Community Volunteer** | Updates ground-level scheme status, provides feedback | Scheme status updates, experience reporting | Smartphone |

### 2.3 Operating Environment

| Parameter | Requirement |
|-----------|------------|
| **Platform** | Android 8.0+, Chrome 80+, Firefox 78+, Safari 14+ |
| **Minimum Device** | 2GB RAM, Quad-core, 50MB storage |
| **Network** | Works offline; 2G/3G minimum for sync |
| **Languages** | Hindi (primary), English, expandable to 8+ |
| **Screen Size** | 320px (mobile) to 1920px (desktop) |

---

## ⚙️ 3. Functional Requirements

### FR-01: Voice Input & Speech Recognition

> **Priority:** 🔴 CRITICAL — Module: AI Interaction Layer

**Requirement:** System SHALL accept voice input in Hindi and English using Web Speech API (online) or Whisper-tiny (offline).

**Flow:** User taps 🎤 → Microphone activates → Audio captured → STT processes → Text returned → NLU processes

**Acceptance Criteria:**
- ✅ Voice input button visible on all primary screens
- ✅ Supports Hindi and English speech
- ✅ Visual feedback during recording (pulse animation)
- ✅ Transcribed text shown to user for confirmation
- ✅ Graceful fallback to text input if STT fails
- ✅ Works offline with cached model (degraded accuracy OK)

---

### FR-02: Natural Language Understanding (NLU)

> **Priority:** 🔴 CRITICAL — Module: AI Interaction Layer

**Requirement:** System SHALL extract structured entities from natural language input (Hindi + English, even mixed).

| Entity | Example Inputs |
|--------|---------------|
| Age | "19 saal", "19 years old", "age 19" |
| Education | "12th pass", "dasvi", "graduate" |
| Income | "2 lakh", "₹200000", "2L income" |
| Location | "gaon", "village", "rural", "city" |
| Gender | "ladki", "female", "mahila", "male" |

**Example:**
- Input: *"Main 12th pass hoon, 19 saal ka, gaon se, family income 2 lakh"*
- Output: `{ age: 19, education: "12th pass", location: "rural", income: 200000 }`

**Acceptance Criteria:**
- ✅ Extracts all 5 entities from mixed Hindi-English input
- ✅ Handles partial information gracefully
- ✅ Asks follow-up questions for missing critical fields
- ✅ Supports 50+ keyword variations per entity
- ✅ Processing time < 200ms on-device

---

### FR-03: Eligibility Score Engine

> **Priority:** 🔴 CRITICAL — Module: Intelligence Layer

**Requirement:** System SHALL calculate a dynamic eligibility score (0-100%) for each scheme based on user profile.

**Scoring Model:**

| Criterion | Weight | Scoring Logic |
|----------|--------|--------------|
| Age Match | 25 pts | Full if in range |
| Education Match | 25 pts | Full if criteria met |
| Income Match | 20 pts | Full if ≤ max, partial |
| Location Match | 15 pts | Full if location eligible |
| Gender Match | 15 pts | Full if gender qualifies |
| **TOTAL** | **100 pts** | **Normalized to 0-100%** |

**Output Format:**
🟢 ≥80% · 🟡 50-79% · 🔴 <50% — Sorted descending, with reasons for score.

**Acceptance Criteria:**
- ✅ Scores all schemes in database against user profile
- ✅ Results sorted descending by score
- ✅ Color-coded: 🟢 ≥80%, 🟡 50-79%, 🔴 <50%
- ✅ Shows reasons for score (matched + missing criteria)
- ✅ Explainable breakdown available on demand
- ✅ Computation time < 500ms for 15+ schemes
- ✅ Handles partial profile (gives partial scores)

---

### FR-04: Document Gap Detection

> **Priority:** 🔴 CRITICAL — Module: Intelligence Layer

**Requirement:** System SHALL compare user's available documents against scheme requirements and provide actionable remediation.

**Flow:** Scheme Requirements → Compare vs User Docs → Gap Analysis (What is it? How to get? Where? How long? Cost?)

**Acceptance Criteria:**
- ✅ Lists all required docs per scheme
- ✅ Marks each as AVAILABLE ✅ or MISSING ⚠️
- ✅ Shows completion % (e.g., 3/6 documents = 50%)
- ✅ Provides 4-field remediation for each missing doc
- ✅ Covers 20+ document types

---

### FR-05: Voice-to-Form Auto Fill

> **Priority:** 🟡 HIGH — Module: Intelligence Layer

**Flow:** 🎤 User Speaks → AI Extracts (Name, Age, DOB, Education, Addr, Income, Bank) → Auto-filled Form → Preview (editable) → 📄 Download PDF / 📤 Share WhatsApp

**Acceptance Criteria:**
- ✅ Auto-fills 8+ form fields from voice/text input
- ✅ User can review and edit before generating PDF
- ✅ PDF generated client-side (no server needed)
- ✅ Form preview shows filled vs empty fields clearly
- ✅ Green highlight for auto-filled fields

---

### FR-06: Trust & Fraud Protection

> **Priority:** 🟡 HIGH — Module: Intelligence Layer

| Feature | Description |
|---------|-------------|
| ✅ Verified Badge | Marks officially confirmed schemes |
| ⭐ Community Rating | 1-5 star rating from real users |
| 🚨 Fraud Alerts | Warns about known scams |
| 📢 Report Fraud | User-submitted scam reports |

**Acceptance Criteria:**
- ✅ Each scheme shows verified/unverified status
- ✅ Community ratings displayed (avg stars + count)
- ✅ Active fraud alerts shown prominently
- ✅ Users can submit fraud reports

---

### FR-07: Community Mode

> **Priority:** 🟡 HIGH — Module: Community Layer

**Flow:** Volunteer submits update → Admin reviews → Approved? → DB / Rejected? → 🗑

**Features:**
- Volunteer can update scheme ground-level status
- Mark scheme as Active / Inactive / Delayed
- Submit text reviews + star ratings
- View community feed of recent updates

**Acceptance Criteria:**
- ✅ Volunteer submission form for scheme updates
- ✅ Status tags: Active / Inactive / Delayed
- ✅ Rating system (1-5 stars + text review)
- ✅ Feed shows latest community updates

---

### FR-08: Impact & Policy Dashboard

> **Priority:** 🟡 HIGH — Module: Dashboard Layer

**Dashboard Modules:**
- 📊 **KPI Cards** — Total Searches, Users Helped, Schemes, Documents
- 📈 **Scheme Demand** — Bar chart by category (sortable)
- 📄 **Missing Docs** — Pie/donut chart (Income Cert 34%, Caste Cert 28%, Bank A/C 22%, Education 16%)
- 🗺️ **Regional Heatmap** — State-wise usage with sortable columns
- 👥 **Demographics Donut** — Gender breakdown

**Acceptance Criteria:**
- ✅ 4 KPI summary cards at top
- ✅ Scheme demand bar chart (sortable)
- ✅ Missing documents pie/donut chart
- ✅ Regional usage table with sortable columns
- ✅ Demographics breakdown chart
- ✅ All charts render from mock data

---

### FR-09: Text-to-Speech (TTS) Output

> **Priority:** 🟡 HIGH — Module: AI Interaction Layer

**Requirement:** System SHALL read out AI responses in Hindi using browser-native speechSynthesis API.

**Acceptance Criteria:**
- ✅ Auto-reads eligibility results aloud
- ✅ User can mute/unmute TTS
- ✅ Supports Hindi voice output
- ✅ Graceful fallback if voice not available

---

### FR-10: Offline Mode & PWA

> **Priority:** 🟡 HIGH — Module: Infrastructure Layer

| Feature | Offline | Online |
|---------|---------|--------|
| Scheme browsing | ✅ (100) | ✅ (700+) |
| Eligibility scoring | ✅ | ✅ |
| Doc gap detection | ✅ | ✅ |
| Voice input (STT) | ⚠️ basic | ✅ full |
| Form fill + PDF | ✅ | ✅ |
| Community ratings | ❌ cached | ✅ live |
| Dashboard analytics | ❌ | ✅ |

**Acceptance Criteria:**
- ✅ App installable as PWA (manifest.json + service worker)
- ✅ Shows online/offline status indicator
- ✅ Core features work without internet
- ✅ Data syncs when connectivity restored
- ✅ Offline cache size < 5MB

---

## 🔧 4. Non-Functional Requirements

| Category | Requirements |
|----------|-------------|
| ⚡ **Performance** | Page load < 3s on 3G · Eligibility calc < 500ms · NLU extraction < 200ms · PDF gen < 2s · App size < 10MB (without STT model) |
| 📱 **Usability** | Voice-first interaction · Max 3 taps to any feature · Font ≥ 16px · High contrast (WCAG AA) · Works on 320px width |
| 🔐 **Security** | AES-256 encryption · Aadhaar NEVER stored · RBAC · GDPR + IT Act 2000 compliant · HTTPS everywhere |
| 📈 **Scalability** | 10K concurrent users · Horizontal microservices · 1M+ user profiles · Add schemes via config (no code change) |
| 🟢 **Reliability** | 99.5% uptime (cloud) · Offline fallback (100% availability) · Graceful degradation · Auto-retry failed sync |
| 🌐 **Localization** | Hindi primary · English secondary · Architecture supports 8+ Indian languages · RTL support (future: Urdu) |

---

## 🔌 5. System Interfaces

| Interface | Technology | Purpose |
|-----------|-----------|---------|
| Web Speech API | Browser API | Voice input/output (STT/TTS) |
| jsPDF | NPM Library | Client-side PDF form generation |
| Service Worker | Browser API | Offline caching & PWA support |
| IndexedDB | Browser API | Local data storage for offline |
| REST APIs | Cloud Backend | Data sync (future) |

---

## 💾 6. Data Requirements

### 6.1 Scheme Data Model

```json
{
  "id":               "String (unique)",
  "name":             "String",
  "shortName":        "String",
  "category":         "Enum [Skill, Loan, Scholarship, Farmer, Housing, Insurance, Financial, Women]",
  "description":      "String (200 chars)",
  "benefits":         "String",
  "criteria": {
    "minAge":         "Number",
    "maxAge":         "Number",
    "education":      "String[]",
    "gender":         "Enum [all, male, female]",
    "location":       "String[]",
    "maxIncome":      "Number"
  },
  "requiredDocs":     "String[]",
  "deadline":         "Date",
  "ministry":         "String",
  "verified":         "Boolean",
  "communityRating":  "Number (1-5)",
  "status":           "Enum [active, inactive]",
  "website":          "URL"
}
```

### 6.2 User Profile Model

```json
{
  "age":              "Number (nullable)",
  "education":        "String (nullable)",
  "income":           "Number (nullable)",
  "location":         "String (nullable)",
  "gender":           "String (nullable)",
  "availableDocs":    "String[] (default: [])",
  "rawText":          "String"
}
```

> ⚠️ All fields nullable — system handles partial profiles gracefully.

---

## 👥 7. User Stories & Use Cases

| ID | Story | Priority |
|----|-------|----------|
| US-01 | As a rural user, I want to **SPEAK in Hindi** and get scheme recommendations so I don't need to read/type. | 🔴 Critical |
| US-02 | As a citizen, I want to see my **ELIGIBILITY SCORE** so I know which schemes I qualify for without guessing. | 🔴 Critical |
| US-03 | As a user, I want to know **WHICH DOCUMENTS I'm missing** and **HOW TO GET THEM** so I can prepare my application. | 🔴 Critical |
| US-04 | As a user, I want the AI to **FILL MY FORM** automatically from my voice input so I don't struggle with paperwork. | 🟡 High |
| US-05 | As a user, I want to know if a scheme is **VERIFIED or potentially fraudulent** so I'm not exploited. | 🟡 High |
| US-06 | As a user without internet, I want the app to **WORK OFFLINE** so I can use it in my village. | 🟡 High |
| US-07 | As a volunteer, I want to **UPDATE scheme status** so users get real ground-level information. | 🟢 Medium |
| US-08 | As an NGO officer, I want to see **ANALYTICS** so I can understand which schemes are most needed in my district. | 🟢 Medium |
| US-09 | As a user, I want to **DOWNLOAD a PDF summary** so I can take it to the government office. | 🟡 High |
| US-10 | As a user, I want to understand **WHY I got a certain score** so I can TRUST the AI recommendation. | 🟡 High |

---

## ✅ 8. Acceptance Criteria Summary

**MUST HAVE (MVP):**
- ☐ Voice input works in Hindi
- ☐ NLU extracts age, education, income, location, gender
- ☐ Eligibility scores calculated (0-100%) for all schemes
- ☐ Document gap detection with remediation steps
- ☐ Form auto-fill from extracted data
- ☐ PDF download of summary
- ☐ Trust badges on schemes
- ☐ Responsive UI (mobile + desktop)

**SHOULD HAVE:**
- ☐ TTS voice output
- ☐ Offline mode with cached schemes
- ☐ Community ratings and reviews
- ☐ Fraud alert warnings
- ☐ Explainable scoring breakdown

**NICE TO HAVE:**
- ☐ Impact dashboard with charts
- ☐ Volunteer update portal
- ☐ WhatsApp sharing
- ☐ IVR phone access
- ☐ Multi-language support (beyond Hindi + English)

---

## 🔗 9. Dependencies & Constraints

| Dependency | Type | Risk |
|-----------|------|------|
| Web Speech API | Browser API | Not available in all browsers |
| jsPDF | NPM library | Client-side only, no server needed |
| React + Vite | Framework | Well-supported, stable |
| Recharts | Chart library | Lightweight, React-native |
| Service Worker | Browser API | Requires HTTPS in production |
| Internet (for sync) | Infrastructure | Mitigated by offline cache |

| Constraint | Impact |
|-----------|--------|
| Hackathon time limit | Focus on core MVP features |
| No real govt APIs | Use curated mock database |
| No Aadhaar integration | Simulated verification |
| Browser-only deployment | No native mobile app in v1 |

---

## 📖 10. Glossary

| Term | Definition |
|------|-----------|
| **Eligibility Score** | 0-100% weighted match of user profile against scheme criteria |
| **Document Gap** | Missing document required for scheme application |
| **Remediation** | Actionable steps to obtain a missing document |
| **Ground-truth data** | Real, community-verified scheme information |
| **Delta sync** | Transferring only changed data (not full database) |
| **RAG** | AI technique that retrieves relevant documents before generating answers |
| **CSC** | Common Service Centre — government digital access points |
| **PWA** | Web app that can be installed and works offline |

---

<div align="center">

### 📋 End of Requirements Document

**Jan Sahayak AI** — Offline-First Local Language AI Scheme & Skill Navigator

*Version 2.0 │ AI Bharat Hackathon 2026*

</div>
