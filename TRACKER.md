# 📋 e-Kapitan Project Tracker

## 📌 Legend
- [ ] **To Do** - Not yet started
- [x] **Done** - Feature is implemented and tested
- 🏗️ **In Progress** - Currently being worked on (Use a `- [ ] 🏗️` to denote)
- 🐛 **Bug** - Known issue to be fixed

---

## 🧱 Kanban Board: Functional Modules

### 📝 To Do
- [ ] **5.1 Resident and Household Management**: Register, update, archive, and search residents; Duplicate resident detection (A1).
- [ ] **5.2 Smart Document Processing**: Generate certificates with QR code and SHA-256 hash verification (A2).
- [ ] **5.3 Intelligent Queue Management**: Priority score computation with explanation (A3).
- [ ] **5.4 Citizen Portal**: Online document requests, appointment scheduling, announcements, services list.
- [ ] **5.5 AI Citizen Assistant**: TF-IDF retrieval + Gemini API answering from knowledge base only (A7).
- [ ] **5.6 Complaint and Incident Management**: Submit, review, assign, track, close; Summarization of trends.
- [ ] **5.7 Decision-Support Dashboard**: Analytics for peak hours, requested services, staff workload, predictive forecast.
- [ ] **5.8 SMS / Push Notifications**: Real-time alerts to officials (Semaphore API + Firebase Cloud Messaging).
- [ ] **5.9 Guest Mode**: Unverified incident reporting and public info viewing for non-residents.
- [ ] **5.10 AI Incident Screening & Prioritization**: Masking, rule-based keywords + AI classification (A5).
- [ ] **5.11 AI-Assisted Task Assignment**: Recommend official based on category, urgency, role, load (A4).
- [ ] **5.12 Absence Handling & Substitute**: Suggest available alternate official if primary is absent.
- [ ] **5.13 Barangay Officials Directory**: Public listing (with disclosure consent) managed by admin.
- [ ] **5.14 Predictive Analytics**: Seasonal forecasting (A6) with advisory alerts.
- [ ] **5.15 Administration and Security**: RBAC, Audit logs, Password hashing, DB Backup/Restore.

### 🔄 In Progress
*(Move tasks here from "To Do" when work begins)*
- *(Empty)*

### ✅ Done
*(Move tasks here from "In Progress" when completed)*
- *(Empty)*

---

## 🧠 Algorithm Implementation Tracker

- [ ] **A1. Duplicate Resident Detection**: Jaro-Winkler + weighted score (Name 0.5, Birth 0.3, Address 0.2). Threshold ≥ 0.85.
- [ ] **A2. Document Verification**: SHA-256 hash of `docID|docType|residentID|residentName|issueDate` + QR code.
- [ ] **A3. Queue Prioritization**: Weighted scoring (Emergency 50, Senior 30, PWD 30, Pregnant 30, Appointment 20).
- [ ] **A4. AI-Assisted Task Assignment**: Score = 0.6 × RoleScore + 0.4 × LoadScore.
- [ ] **A5. AI Incident Screening**: TF-IDF similarity (≥0.9 for spam), rule-based urgency, Gemini classification.
- [ ] **A6. Seasonal Forecasting**: Seasonal average; F(m) ≥ (1.25) × mean triggers advisory.
- [ ] **A7. AI Citizen Assistant**: TF-IDF (Top 3 entries, threshold ≥ 0.2) + Gemini constrained generation.

---

## 🐛 Bug Tracker & Known Issues

- [ ] **BUG-001**: *Example bug description* - [Open] (Priority: High)

---

## 🔒 Security & Privacy Checklist

- [ ] **Data Minimization:** Informing residents of the purpose of data collection (RA 10173).
- [ ] **RBAC (Role-Based Access Control):** Enforced across all modules.
- [ ] **Audit Logging:** Non-editable, logs all access to resident records (user, record, action, timestamp).
- [ ] **Password Hashing:** SHA-256 (via Node.js `crypto`) or bcrypt used securely.
- [ ] **Data Masking:** PII (names, contact numbers, addresses) masked BEFORE calling Gemini API.
- [ ] **Guest Limitations:** Guest endpoints restricted from exposing ANY resident data.
- [ ] **Consent:** Public directory only shows information officials consented to disclose.

---

## 🧪 Testing & Evaluation Progress

- [ ] **Duplicate detection**: Records with planted duplicates (Metrics: Precision, recall, F1).
- [ ] **Document verification**: Valid vs. tampered/non-existent (Metrics: Verification accuracy).
- [ ] **Queue prioritization**: Sample requests with expected order (Metrics: Test-case pass rate).
- [ ] **Task assignment**: Sample reports w/ secretary's choice (Metrics: Agreement rate).
- [ ] **Incident prioritization**: Labeled sample reports (Metrics: Accuracy; recall for urgent).
- [ ] **Seasonal forecasting**: Held-out months (Metrics: MAE, MAPE).
- [ ] **Citizen assistant**: In-scope & out-of-scope questions (Metrics: Correct-answer/refusal rate).

---

## 📝 Key Architecture Guidelines Checklist
*Reminders for AI coding assistants and developers during implementation:*
- [ ] All automated features (A1-A7) are **advisory only** and require human confirmation.
- [ ] **No auto-merge, auto-delete, or auto-assign** behavior.
- [ ] Keep algorithm parameters (weights, thresholds, keyword lists) in **configuration**, not hardcoded.
- [ ] Always return an **explanation** string alongside priority/decision scores.
- [ ] Ensure **rule-based urgency** logic functions as a fallback when the Gemini API is down.
