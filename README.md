# e-Kapitan

**e-Kapitan** is a web-based intelligent barangay information management and decision support system. It is designed to centralize resident and household data, digitize frontline barangay services, automate routine tasks, and provide officials with data-driven and predictive insights for better planning.

## 🌟 Key Features

*   **Resident and Household Management:** Centralized profiling, archiving, and address-based search, featuring intelligent duplicate detection.
*   **Smart Document Processing:** Automated generation of barangay clearances, certificates of residency, and indigency with QR code/SHA-256 hash authenticity verification.
*   **Intelligent Queue Management:** Explainable prioritization of service requests giving precedence to emergency cases, senior citizens, PWDs, and pregnant individuals.
*   **Citizen Portal:** Online interface for residents to request documents, schedule appointments, submit complaints, and view announcements.
*   **AI Citizen Assistant:** A web-based assistant powered by Google Gemini to answer resident questions solely from the barangay's configured knowledge base.
*   **Complaint and Incident Management:** Streamlined reporting, AI-assisted screening, prioritization, and task assignment to appropriate barangay officials.
*   **Decision-Support Dashboard:** Insights into peak office hours, requested services, staff workload, and predictive forecasting for seasonal issues (like dengue or assistance requests).
*   **SMS & Push Notifications:** Real-time alerts for officials upon emergency incident reporting.
*   **Guest Mode:** Allows non-residents to report incidents or view public information without accessing resident personal data.

## 👥 User Roles

*   **Administrator:** Manages user accounts, system configuration, and directory updates.
*   **Barangay Captain:** Confirms/rejects AI recommendations, views reports, and monitors the decision-support dashboard.
*   **Barangay Secretary:** Confirms/rejects task assignments, manages documents and records processing.
*   **Other Authorized Personnel (Kagawads):** Role-restricted access (e.g., Health, Peace & Order, DRR Committees).
*   **Resident:** Registered citizens using the Citizen Portal.
*   **Guest:** Unregistered users limited to incident reporting and viewing public info.

## 💻 Tech Stack

*   **Frontend:** React.js, JavaScript
*   **Backend Runtime:** Node.js
*   **Database:** PostgreSQL
*   **AI Integration:** Google Gemini API (Gemini 1.5 Flash)
*   **Messaging:** Semaphore API (SMS), Firebase Cloud Messaging (Push Notifications)
*   **Security:** SHA-256 (Node.js `crypto`) for hashing and verification.

## 🚀 Getting Started

*(Instructions for local development)*

### Prerequisites
*   Node.js installed (v18+)
*   PostgreSQL installed and running
*   Git

### Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/user-kyo/eKapitan.git
    cd eKapitan
    ```

2.  **Install Frontend Dependencies:**
    ```bash
    cd frontend
    npm install
    ```

3.  **Install Backend Dependencies (if separated):**
    ```bash
    cd backend
    npm install
    ```

4.  **Configure Environment Variables:**
    *   Create a `.env` file in the root backend/frontend folders as required and configure your PostgreSQL database credentials, Gemini API keys, and messaging API credentials.

5.  **Run the Development Servers:**
    *   **Frontend:** `npm run dev` (inside `/frontend`)
    *   **Backend:** `npm run dev` (inside `/backend`)

## 🛡️ Privacy and Security Guidelines

*   **Role-Based Access Control (RBAC)** restricts data access based on user roles.
*   **No Auto-Execution:** All AI and automated features are advisory only and require human confirmation.
*   **Data Masking:** Personally Identifiable Information (PII) is masked prior to interacting with external AI services.
*   **Audit Logging:** Non-editable chronological logs are generated for all resident record accesses and system changes.

---
*This system is being developed as part of a thesis proposal: "The Effectiveness of e-Kapitan in Improving Barangay Information Management, Service Delivery, and Administrative Decision-Making" (Laguna College, San Pablo City, 2026).*
