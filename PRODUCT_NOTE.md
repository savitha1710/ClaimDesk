# ClaimDesk – Product Note

## 1. Product Overview

ClaimDesk is a web-based motor own-damage insurance claims management system. It allows car owners to submit and track insurance claims while helping insurance operations teams manage, review, and process claims efficiently.

## 2. Problem Statement

Customers often face difficulties when filing insurance claims because they are unsure about the required documents and cannot easily track claim progress.

Insurance operations teams also face challenges managing multiple claims, reviewing documents, updating claim statuses, and communicating with customers.

## 3. Proposed Solution

ClaimDesk provides two separate interfaces connected to a common backend and database:

- **Customer Portal:** Customers can verify their policy, submit a motor damage claim, provide incident details, upload supporting documents, and track claim progress.
- **Operations Portal:** Operations employees can view claims, search and filter them, review claim details, manage documents, update statuses, and maintain claim history.

## 4. Target Users

1. Car owners who need to file and track motor insurance claims.
2. Insurance operations employees who review and manage claims.

## 5. Core Features – Level 1

### Customer Portal
- Policy verification using policy number and vehicle registration.
- New claim submission.
- Incident and vehicle damage details.
- Garage and repair estimate information.
- Supporting document submission.
- Unique claim ID generation.
- Claim status and timeline tracking.
- Missing document information and next steps.

### Operations Portal
- Claims dashboard with database-driven statistics.
- Claims queue with search, filtering, and sorting.
- Detailed claim information.
- Document and repair estimate review.
- Claim status updates.
- Internal notes and document requests.
- Claim activity history and audit trail.

## 6. Technology Stack

- Frontend: React.js with Vite
- Styling: Tailwind CSS
- Backend: Node.js and Express.js
- Database: MongoDB with Mongoose
- Charts: Recharts
- Icons: Lucide React

## 7. System Architecture

The Customer Portal and Operations Portal communicate with a shared Express.js backend through REST APIs. The backend stores and retrieves claim, policy, document, and activity information from MongoDB.

## 8. Project Scope

The current implementation focuses on **Level 1**, including the customer application, operations dashboard, backend APIs, and persistent database.

Future levels may introduce automated claim triage, payout calculations, SLA management, notifications, and an AI agent with human approval.

## 9. Expected Outcome

A functional insurance claims management platform where customers can submit and track claims and operations employees can manage those claims through a centralized system. Both interfaces display consistent, database-backed information.
