# cfg-outlawed — Intelligent Legal-Aid Knowledge & Case Management Platform

An AI-powered legal-aid knowledge and case management platform built for **OutLawed India** as part of the Code for Good mock hackathon. It empowers grassroots paralegal volunteers (*Nyaaya Mitras*), case managers, and lawyers to capture, discover, verify, and act on community legal knowledge across Karnataka.

---

## Problem Statement

**OutLawed India** trains and supports *Nyaaya Mitras* (Paralegal Volunteers) who serve underserved communities across districts in Karnataka through initiatives like the *Nyaaya Prayaana Fellowship*. As their grassroots work scales, field observations, case histories, documents, and lessons learned become scattered across formats, languages, and locations.

**Our solution addresses five core challenges:**
1. **Learning from Previous Cases:** Centralizes historical cases and documents so teams can quickly surface relevant precedents and guidance via RAG (Retrieval-Augmented Generation).
2. **Lawyer-in-the-Loop Verification:** Lawyers review, verify, and enrich AI-generated RAG outputs with practical suggestions before they guide field-level action.
3. **Working Across Languages:** Bridges regional languages (such as Kannada and Hindi) used by communities and *Nyaaya Mitras* with formal English legal documentation.
4. **Connecting Field & Central Teams:** Creates a shared workflow linking grassroots volunteers, district coordinators, and central legal reviewers.
5. **Protecting Sensitive Information:** Enforces role-based access control so private client and case data is only accessible to authorized personnel.

---

## Key Features

- **Case Management:** Capture, organize, and track legal-aid cases, field observations, and supporting documents in a centralized repository.
- **RAG-Powered Legal Assistant:** Semantic search and Retrieval-Augmented Generation over past cases and legal resources to provide context-aware guidance.
- **Lawyer Verification & Suggestions:** Dedicated review workflow allowing lawyers to validate RAG-generated outputs, correct inaccuracies, and attach actionable recommendations.
- **Role-Based Access Control (RBAC):** Distinct views and permissions tailored for *Nyaaya Mitras* (field workers), lawyers/reviewers, and administrators.
- **Community Insights:** Helps central teams identify recurring legal issues and district-level patterns to guide decision-making.

---

## Tech Stack

- **Frontend:** React, JavaScript, CSS
- **Backend:** Node.js, Express
- **Database:** MongoDB
- **AI / Search:** Retrieval-Augmented Generation (RAG) pipeline with vector search
- **Authentication:** Role-based login & session management

---

## Project Structure

```text
cfg-outlawed/
├── outlawed-code-for-good-mock/   # Main application source code
└── package-lock.json              # Dependency lock file
Getting Started
Prerequisites
Node.js (v16 or higher recommended)

npm

MongoDB (local instance or MongoDB Atlas connection string)

Installation
Clone the repository:

Bash
git clone [https://github.com/SyamNune/cfg-outlawed.git](https://github.com/SyamNune/cfg-outlawed.git)
Navigate to the project directory:

Bash
cd cfg-outlawed/outlawed-code-for-good-mock
Install dependencies:

Bash
npm install
Configure environment variables (create a .env file with your MongoDB URI and any RAG/LLM API keys required by the project):

Code snippet
MONGO_URI=your_mongodb_connection_string
# Add any additional API keys or port configs here
Start the application:

Bash
npm start
(Update to npm run dev if your package.json uses Vite or nodemon.)

Contributors
@SyamNune

@dhanush290707 (Battula Dhanush Sai Pavan)
