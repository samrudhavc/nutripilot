# 🥑 NutriPilot — AI Nutrition Assistant

NutriPilot is a production-ready, AI-powered Nutrition Assistant built exclusively on the **IBM Cloud** ecosystem. It provides users with personalized nutrition advice, meal planning, BMI tracking, and real-time AI consultations using the **IBM Bee Agent Framework** and **watsonx.ai (Granite foundation models)**.

---

## 🚀 Key Features

*   **AI Nutrition Agent:** Powered by IBM Bee Agent Framework and watsonx.ai (Granite series), acting as an expert digital dietitian.
*   **Multi-Platform Access:**
    *   **Web Dashboard:** Responsive, modern React + Vite + Tailwind CSS interface.
    *   **Mobile App:** Smooth, cross-platform Flutter mobile experience.
*   **Personalized Dietary Insights:** Track BMI, daily calorie goals, water intake, and nutrient distributions.
*   **Goal-Oriented Meal Planning:** Automated meal recommendations based on specific goals (Weight loss, Weight gain, Disease-specific management).
*   **Secure Authentication:** Integrated with IBM App ID for enterprise-grade OAuth 2.0 / OIDC JWT-based identity management.
*   **NoSQL Data Store:** Leveraging IBM Cloudant for scalable, highly-available JSON documents.
*   **Serverless Deployment:** Hosted on IBM Code Engine for automatic scaling and high reliability.

---

## 🛠 Tech Stack & IBM Cloud Ecosystem

| Component | Technology | Description |
| :--- | :--- | :--- |
| **Backend API** | FastAPI (Python 3.11+) | Asynchronous, high-performance RESTful API |
| **Frontend (Web)** | React (TypeScript), Vite, Tailwind CSS | High-fidelity, responsive developer dashboard |
| **Frontend (Mobile)** | Flutter (Dart) | Modern, fast cross-platform mobile application |
| **AI Agent Logic** | IBM Bee Agent Framework | Semantic orchestration & memory-based agentic workflows |
| **Foundation Model** | IBM watsonx.ai (Granite Instruct) | Industry-leading enterprise-grade LLM |
| **Identity Provider** | IBM App ID | Secure JWT authentication & user session management |
| **Database** | IBM Cloudant (NoSQL) | Fully managed Apache CouchDB-compatible JSON store |
| **Compute / Hosting** | IBM Code Engine | Serverless deployment platform for containerized apps |
| **Storage** | IBM Cloud Object Storage | Secure, scalable storage for assets and exports |
| **Observability** | IBM Log Analysis & Monitoring | End-to-end telemetry and logs tracking |

---

## 📂 Project Directory Structure

```text
nutripilot/
├── .github/
│   └── workflows/            # CI/CD pipelines (IBM Code Engine Deployment)
├── ai-agent/                 # IBM Bee Agent Logic & Orchestration
│   ├── agents/               # Custom agent definitions (dietitian, planner)
│   ├── prompt_templates/     # Structured system prompts & few-shot examples
│   └── tools/                # Agent tools (calorie lookup, BMI calculator)
├── backend/                  # FastAPI Application
│   ├── requirements.txt      # Python dependencies
│   ├── .env.example          # Template for backend environment variables
│   ├── app/
│   │   ├── main.py           # Application entry point
│   │   ├── api/              # API router and endpoints (auth, meals, users, chat)
│   │   ├── core/             # Configuration, security, and JWT verification
│   │   ├── crud/             # Database queries and transaction helpers
│   │   ├── db/               # Cloudant database connection initialization
│   │   ├── models/           # Pydantic schemas and models
│   │   └── services/         # watsonx / Bee Agent communication services
│   └── tests/                # Unit and integration test suites
├── docs/                     # Project documentation
│   ├── api/                  # API Specifications (OpenAPI specs)
│   ├── architecture/         # System Architecture (ARCHITECTURE.md)
│   └── database/             # Database Schema & Collections (SCHEMA.md)
├── frontend-mobile/          # Flutter Mobile Application
│   ├── pubspec.yaml          # Flutter dependencies
│   └── lib/
│       ├── core/             # Theme, network client, and constants
│       ├── models/           # Dart data models (user, meal, chat_message)
│       ├── providers/        # State management (Riverpod/Provider)
│       ├── screens/          # Screens (Home, Login, BMI Tracker, Chat, Profile)
│       ├── services/         # API Services (Auth, Nutrition, Chat)
│       └── widgets/          # Reusable UI components
├── frontend-web/             # React Web Application
│   ├── package.json          # Node dependencies
│   ├── tailwind.config.js    # Tailwind layout configurations
│   └── src/
│       ├── main.tsx          # Application entry point
│       ├── index.css         # Global styles & Tailwind directives
│       ├── components/       # Reusable components (buttons, cards, inputs)
│       ├── hooks/            # Custom React hooks (auth, analytics)
│       ├── layouts/          # Page layouts (Dashboard layout, Auth layout)
│       ├── pages/            # View pages (Dashboard, DietitianChat, Profile)
│       ├── services/         # Client-side API integration services
│       └── store/            # State management (Zustand/Redux)
└── scripts/                  # Utility scripts (seed data, migrations)
```

---

## ⚙️ Setup and Installation Instructions

### Prerequisites
Ensure you have the following installed on your machine:
*   **Python** (v3.11 or higher)
*   **Node.js** (v18 or higher) & npm
*   **Flutter SDK** (v3.10 or higher)
*   **IBM Cloud Account** with access to watsonx.ai, Cloudant, and App ID.

---

### 1. Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
   ```
3. Install the required Python packages:
   ```bash
   pip install -r requirements.txt
   ```
4. Configure your environment variables:
   ```bash
   cp .env.example .env
   ```
   Open `.env` and fill in your IBM Cloud credentials:
   ```env
   # IBM App ID Configuration
   APPID_TENANT_ID=your_appid_tenant_id
   APPID_CLIENT_ID=your_appid_client_id
   APPID_SECRET=your_appid_secret
   APPID_OAUTH_SERVER_URL=https://...oauth.sec.ibm.com/oauth/v4/...

   # IBM Cloudant Configuration
   CLOUDANT_API_KEY=your_cloudant_api_key
   CLOUDANT_URL=https://your_cloudant_instance.cloudantnosqldb.appdomain.cloud
   CLOUDANT_DB_USERS=users
   CLOUDANT_DB_MEALS=meals
   CLOUDANT_DB_HISTORY=history
   CLOUDANT_DB_CHAT=chat

   # IBM watsonx.ai Configuration
   WATSONX_API_KEY=your_watsonx_api_key
   WATSONX_PROJECT_ID=your_watsonx_project_id
   WATSONX_URL=https://us-south.ml.cloud.ibm.com
   WATSONX_MODEL_ID=ibm/granite-3-0-8b-instruct
   ```
5. Start the backend development server:
   ```bash
   uvicorn app.main:app --reload
   ```
   The API will be accessible at `http://localhost:8000` and automatic API documentation can be viewed at `http://localhost:8000/docs`.

---

### 2. Frontend Web Setup

1. Navigate to the web frontend directory:
   ```bash
   cd frontend-web
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the root of `frontend-web` to connect to the backend and App ID:
   ```env
   VITE_API_URL=http://localhost:8000/api/v1
   VITE_APPID_CLIENT_ID=your_appid_client_id
   VITE_APPID_DISCOVERY_ENDPOINT=https://...oauth.sec.ibm.com/oauth/v4/.../.well-known/openid-configuration
   ```
4. Spin up the Vite development server:
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser.

---

### 3. Frontend Mobile Setup

1. Navigate to the mobile frontend directory:
   ```bash
   cd frontend-mobile
   ```
2. Fetch Dart packages:
   ```bash
   flutter pub get
   ```
3. Create a configuration file or define environment arguments. For example, to run the application targeting a local backend server:
   ```bash
   flutter run --dart-define=API_URL=http://localhost:8000/api/v1
   ```
   *(Note: For Android Emulators, use `http://10.0.2.2:8000/api/v1` instead of `localhost`)*

---

### 4. AI Agent Configuration

The core intelligence of NutriPilot resides in `ai-agent/`.
*   It orchestrates the conversation using the **IBM Bee Agent Framework**.
*   Custom tools within `ai-agent/tools` enable the agent to query calorie information, perform nutritional math, or check safe food guidelines against user history.
*   Make sure your `WATSONX_API_KEY` and `WATSONX_PROJECT_ID` are configured correctly in your backend `.env` file, as the backend directly communicates with the AI agent services.

---

## 🏗 System Architecture

```text
               ┌───────────────────────┐
               │    React Web App      │◄────┐
               │  (Vite, Tailwind)     │     │
               └──────────┬────────────┘     │
                          │                  │  OAuth 2.0 / OIDC
                          ▼ (Secure Requests)│  JWT Auth Flow
               ┌───────────────────────┐     │
               │   Flutter Mobile App  │◄────┼─────► [ IBM App ID ]
               │     (iOS/Android)     │     │
               └──────────┬────────────┘     │
                          │                  │
                          ▼ (Secure JWTs)    │
  ┌──────────────────────────────────────────┼─────────────────────────┐
  │  BACKEND SERVICE                         │                         │
  │                       ┌──────────────────┴─┐                       │
  │                       │   FastAPI Engine   │                       │
  │                       └────────┬───────────┘                       │
  │                                │                                   │
  │                                ▼ (Process request)                 │
  │                       ┌────────────────────┐                       │
  │                       │ IBM Bee Agent FW   │                       │
  │                       └────────┬───────────┘                       │
  │                                │                                   │
  │             ┌──────────────────┴──────────────────┐                │
  │             ▼                                     ▼                │
  │    [ IBM Cloudant DB ]                   [ IBM watsonx.ai ]        │
  │    (Users/Meals/Chat Logs)               (Granite Instruct LLM)    │
  └────────────────────────────────────────────────────────────────────┘
```

For more architectural specifics, UML class diagrams, and sequential flows, refer to `docs/architecture/ARCHITECTURE.md`.

---

## 💾 Database Schema

NutriPilot utilizes **IBM Cloudant**'s scalable, NoSQL document architecture. Documents are distributed across four main logical databases:
1.  **Users:** Demographic profiles, weight, height, and fitness goals.
2.  **Meals:** Logged meals with calorie and macronutrient breakdowns.
3.  **History:** Rolling daily summaries of caloric intakes, water consumption, and BMI stats.
4.  **Chat:** Threaded conversational history with the AI Assistant to provide context-aware feedback.

Detailed schema definitions, sample JSON structures, and index patterns are available in `docs/database/SCHEMA.md`.

---

## 🧪 Testing

To run tests in the backend FastAPI application:
```bash
cd backend
pytest
```

To run unit tests for the Flutter application:
```bash
cd frontend-mobile
flutter test
```

To run unit and component tests for the React application:
```bash
cd frontend-web
npm run test
```

---

## 📄 License
This project is developed as part of the M.Tech curriculum and is for academic and demonstration purposes. All rights reserved.
