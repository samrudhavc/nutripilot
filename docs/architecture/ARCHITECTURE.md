# System Architecture

## 1. Component Diagram
- **Client Tier:** React (Web), Flutter (Mobile)
- **API Tier:** FastAPI (Python)
- **Security:** IBM App ID (OIDC)
- **Logic Tier:** IBM Bee Agent Framework
- **Model Tier:** IBM watsonx.ai (Granite)
- **Data Tier:** IBM Cloudant (NoSQL)

## 2. Interaction Flow
1. User logs in via React/Flutter using IBM App ID.
2. App ID returns a JWT.
3. Client sends JWT to FastAPI backend.
4. FastAPI validates JWT with App ID.
5. FastAPI interacts with IBM Bee Agent for nutritional logic.
6. Bee Agent calls watsonx.ai (Granite) for AI reasoning.
7. Data is persisted/retrieved from IBM Cloudant.

## 3. Deployment
- **IBM Code Engine:** Serverless hosting for Backend and Web.
- **IBM Continuous Delivery:** Automated pipelines from GitHub.
