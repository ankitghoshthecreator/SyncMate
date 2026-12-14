# SyncMate

**An AI-powered scheduling assistant that negotiates meetings, checks availability, and coordinates calendars through natural conversations.**

SyncMate aims to make scheduling meetings effortless. Instead of repeatedly exchanging messages to find a suitable time, users can let an AI assistant understand scheduling requests, check calendar availability, suggest alternatives, and coordinate a mutually acceptable meeting time.

The project is being developed around an integrated messaging experience, with AI-powered scheduling as its core capability.

---

## The Problem

Scheduling a meeting often involves unnecessary back-and-forth communication:

- Finding a time that works for everyone.
- Checking existing calendar commitments.
- Suggesting alternative time slots.
- Coordinating changes when someone is unavailable.
- Finally creating the calendar event.

SyncMate aims to automate this process through conversational AI.

## Core Features

### 1. AI-Powered Scheduling
- Understand natural-language scheduling requests.
- Extract meeting details such as date, time, duration, participants, and purpose.
- Identify missing or ambiguous information.

### 2. Intelligent Availability Checking
- Check calendar availability before proposing a meeting.
- Identify conflicting events.
- Find suitable alternative time slots.

### 3. Autonomous Scheduling Negotiation
- Communicate proposed time slots to participants.
- Handle acceptance, rejection, and counterproposals.
- Continue negotiating until participants agree on a suitable time.

### 4. Integrated Messaging
- Provide an inbuilt messaging experience.
- Support conversations between users.
- Integrate the AI scheduling assistant into conversations.
- Support real-time message updates.

### 5. Calendar Management
- Create calendar events after confirmation.
- Prevent scheduling conflicts.
- Explore integrations with external calendar providers.

---

## How It Works

```mermaid
flowchart TD
    A[User sends scheduling request] --> B[AI processes message]
    B --> C[Extract meeting details]
    C --> D[Check calendar availability]
    D --> E{Available?}
    E -->|Yes| F[Propose or confirm time]
    E -->|No| G[Find alternative slots]
    G --> H[Send alternatives]
    H --> I[Participant responds]
    I --> J{Agreed?}
    J -->|No| G
    J -->|Yes| K[Create calendar event]
    F --> K
    K --> L[Notify participants]
```

## Planned Technology Stack

| Component | Technology |
|---|---|
| Frontend | Next.js |
| Backend | Node.js |
| Language | TypeScript |
| Database | PostgreSQL (Neon) |
| Real-time capabilities | Neon Realtime |
| Authentication | Better Auth (planned) |
| AI processing | LLM-based natural language understanding |
| AI integration | MCP (Model Context Protocol) |

The technology stack may evolve as the project develops.

## High-Level Architecture

```text
                  SYNCMATE
                     |
          +----------+----------+
          |                     |
     Web Application       Messaging Layer
       (Next.js)           (Real-time)
          |                     |
          +----------+----------+
                     |
               Backend API
            (Node.js + TypeScript)
                     |
          +----------+----------+
          |          |          |
       AI Agent   PostgreSQL  Calendar
          |       (Neon)     Integration
          |
      MCP Tools
          |
    Scheduling Logic
          |
    Availability Checking
          |
    Meeting Negotiation
```

## Project Roadmap

- [ ] Initialize Node.js and TypeScript backend.
- [ ] Configure Neon PostgreSQL connection.
- [ ] Design database schema.
- [ ] Implement user authentication.
- [ ] Build messaging and conversation management.
- [ ] Implement real-time messaging.
- [ ] Integrate an LLM for natural-language understanding.
- [ ] Build calendar availability checking.
- [ ] Implement scheduling negotiation logic.
- [ ] Integrate calendar event creation.
- [ ] Add MCP tools for scheduling operations.
- [ ] Deploy the application.

## Getting Started

The project is currently in its initial setup stage.

### Prerequisites

- Node.js
- npm
- PostgreSQL database (Neon)
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/SyncMate.git
cd SyncMate
```

Install dependencies:

```bash
npm install
```

Configure environment variables by creating a `.env` file:

```env
DATABASE_URL=your_neon_database_connection_string
```

Never commit your `.env` file or expose database credentials.

### Development

The development scripts will be added as the backend is initialized.

---

## Vision

SyncMate aims to move meeting scheduling from manual coordination to intelligent, conversation-driven automation.

Rather than simply suggesting available calendar slots, SyncMate is designed to handle the communication and negotiation required to reach an agreement.

**Less back-and-forth. Smarter scheduling.**

---

## Project Status

<text>Early development — infrastructure setup and initial implementation pending.</text>

This repository will evolve as the core messaging, AI, and scheduling capabilities are developed.