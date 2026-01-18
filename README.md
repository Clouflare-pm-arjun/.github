# Cloudflare Feedback Management System

A comprehensive, serverless feedback management platform built entirely on Cloudflare Workers, D1, R2, Workers AI, and AutoRAG. This system aggregates feedback from multiple sources, processes it using AI to extract insights, and provides an intelligent dashboard for searching and visualizing feedback data.

## 🌟 Overview

This project is a prototype feedback management system that demonstrates the power of Cloudflare's edge computing platform. It collects feedback from various channels (support tickets, GitHub, Discord, email, Twitter, forums), processes it using AI to extract themes, urgency, sentiment, and value scores, then provides an intelligent search interface powered by AutoRAG.

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Feedback Sources                              │
│  Support │ Discord │ GitHub │ Email │ Twitter │ Forums         │
└─────────────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│              feedback-aggregator (Cloudflare Worker)            │
│  • Receives feedback via REST API                               │
│  • Validates and stores in D1 Database                          │
│  • Triggers workflow processing                                 │
└─────────────────────────────────────────────────────────────────┘
                         │
                    ┌────┴────┐
                    │         │
                    ▼         ▼
        ┌──────────────┐  ┌──────────────────────┐
        │   D1 Database │  │ feedback-workflow    │
        │  (SQLite)     │  │ (Cloudflare Workflows)│
        └──────────────┘  └──────────────────────┘
                                 │
                                 ▼
                    ┌───────────────────────────┐
                    │   Workers AI              │
                    │   (@cf/meta/llama-3-8b)   │
                    │   Extract: themes, urgency,│
                    │   value, sentiment        │
                    └───────────────────────────┘
                                 │
                                 ▼
                    ┌───────────────────────────┐
                    │   R2 Storage              │
                    │   (Processed Feedback)    │
                    │   feedback-{id}.json      │
                    └───────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         feedback-dashboard (Next.js on Cloudflare Pages)        │
│  • Visualizes feedback data with charts                         │
│  • AI-powered search using AutoRAG                              │
│  • Real-time streaming responses                                │
│  • Dark mode support                                            │
└─────────────────────────────────────────────────────────────────┘
                         │
                    ┌────┴────┐
                    │         │
                    ▼         ▼
        ┌──────────────┐  ┌──────────────────────┐
        │   R2 Storage │  │   AI Search (AutoRAG) │
        │  (Read Data) │  │   Semantic Search     │
        └──────────────┘  └──────────────────────┘
```

## 📦 Components

### 1. **feedback-aggregator**
Cloudflare Worker that serves as the entry point for all feedback ingestion.

**Features:**
- Multi-source feedback ingestion (support, Discord, GitHub, email, Twitter, forums)
- D1 database storage with structured schema
- RESTful API with OpenAPI/Swagger documentation
- Service binding integration with workflow worker
- Queue processing endpoint for batch operations

**Tech Stack:**
- Cloudflare Workers
- D1 Database (SQLite)
- TypeScript

**Key Endpoints:**
- `POST /feedback` - Submit new feedback
- `GET /feedback` - Query feedback with filters
- `POST /process-queue` - Trigger workflow processing
- `GET /docs` - Interactive Swagger UI

### 2. **feedback-workflow**
Cloudflare Workflows-powered service that processes feedback using AI.

**Features:**
- AI-powered extraction of themes, urgency, value, and sentiment
- Automatic theme categorization from predefined Cloudflare themes
- Retry logic with exponential backoff
- R2 storage for processed feedback
- Background processing with in-memory queue

**Tech Stack:**
- Cloudflare Workflows
- Workers AI (@cf/meta/llama-3-8b-instruct)
- R2 Object Storage
- TypeScript

**Extracted Data:**
- **Themes**: Cloudflare-related themes (Workers, R2, D1, KV, Pages, AI, etc.)
- **Urgency**: low, medium, high, critical
- **Value**: 0-100 importance score
- **Sentiment**: positive, neutral, negative

### 3. **feedback-dashboard**
Modern Next.js dashboard for visualizing and searching feedback.

**Features:**
- Interactive charts (category distribution, daily trends)
- AI-powered search using Cloudflare AutoRAG
- Real-time streaming search responses
- Feedback table with filtering and sorting
- Dark mode support
- Responsive design

**Tech Stack:**
- Next.js 15 (App Router)
- OpenNext.js for Cloudflare deployment
- Recharts for data visualization
- TypeScript
- Tailwind CSS

**Key Features:**
- **Chat Interface**: Natural language queries with streaming AI responses
- **Visual Analytics**: Pie charts for category distribution, bar charts for daily trends
- **Data Table**: Sortable, filterable feedback display
- **AutoRAG Integration**: Semantic search across all processed feedback

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ and npm
- Cloudflare account with:
  - Workers AI enabled
  - D1 Database access
  - R2 Storage access
  - AutoRAG configured
- Wrangler CLI: `npm install -g wrangler`

### Deployment Order

1. **Deploy feedback-workflow**
   ```bash
   cd feedback-workflow
   npm install
   npm run deploy
   ```

2. **Deploy feedback-aggregator**
   ```bash
   cd feedback-aggregator
   npm install
   npm run deploy
   ```

3. **Deploy feedback-dashboard**
   ```bash
   cd feedback-dashboard
   npm install
   npm run deploy
   ```

> **Note**: See individual component READMEs for detailed setup instructions, including database creation, R2 bucket setup, and environment variable configuration.

## 🛠️ Technology Stack

### Core Platform
- **Cloudflare Workers**: Serverless compute at the edge
- **Cloudflare Workflows**: Orchestration for multi-step processes
- **D1 Database**: Distributed SQLite database
- **R2 Storage**: S3-compatible object storage

### AI & Search
- **Workers AI**: On-demand AI inference using `@cf/meta/llama-3-8b-instruct`
- **AutoRAG**: Semantic search and retrieval-augmented generation

### Frontend
- **Next.js 15**: React framework with App Router
- **OpenNext.js**: Cloudflare adapter for Next.js
- **Recharts**: Data visualization library
- **Tailwind CSS**: Utility-first CSS framework

### Development
- **TypeScript**: Type-safe development
- **Wrangler**: Cloudflare Workers CLI
- **Vitest**: Unit testing framework

## 📊 Data Flow

1. **Ingestion**: Feedback arrives at aggregator worker via REST API
2. **Storage**: Raw feedback stored in D1 database with metadata
3. **Processing**: Workflow worker receives feedback and processes via AI
4. **Extraction**: AI extracts themes, urgency, value, and sentiment
5. **Persistence**: Processed feedback stored in R2 as JSON files
6. **Visualization**: Dashboard reads from R2 and provides search/analytics

## 🔍 Key Features

### AI-Powered Insights
- Automatic theme extraction from 18 predefined Cloudflare themes
- Urgency classification (low → critical)
- Value scoring (0-100)
- Sentiment analysis (positive/neutral/negative)

### Intelligent Search
- Natural language queries powered by AutoRAG
- Streaming responses for real-time feedback
- Semantic understanding of feedback content
- Context-aware search results

### Analytics & Visualization
- Category distribution (pie charts)
- Daily feedback trends (bar charts)
- Sortable, filterable data tables
- Real-time data updates

## 📚 Documentation

Each component has detailed documentation:

- **[feedback-aggregator/README.md](./feedback-aggregator/README.md)** - Aggregator setup, API docs, database schema
- **[feedback-workflow/README.md](./feedback-workflow/README.md)** - Workflow processing, AI extraction, R2 storage
- **[feedback-dashboard/README.md](./feedback-dashboard/README.md)** - Dashboard deployment, search features

## 🧪 Testing

### Interactive Testing (Production)
Both aggregator and workflow workers include Swagger UI at `/docs` endpoints for interactive API testing.

### Local Development
```bash
# Terminal 1: Aggregator
cd feedback-aggregator
npm run dev

# Terminal 2: Workflow
cd feedback-workflow
npm run dev

# Terminal 3: Dashboard
cd feedback-dashboard
npm run dev
```

## 🔐 Configuration

### Required Cloudflare Resources
- D1 Database: `feedback-db`
- R2 Bucket: `feedback-processed`
- AutoRAG Index: `feedback-ai-search`
- Workers AI: `@cf/meta/llama-3-8b-instruct` model access

### Environment Variables
- `CF_ACCOUNT_ID`: Cloudflare account ID
- `CF_API_TOKEN`: Cloudflare API token (stored as Wrangler secret)

## 🚧 Future Enhancements

- **Slack Notifications**: Send alerts when critical issues are detected. Integrate in the workflow
- **Persistent Queues**: Migrate to Cloudflare Queues for better reliability
- **Advanced Analytics**: More visualization options and export capabilities
- **Multi-tenant Support**: Organization-level feedback isolation
- **Webhook Integrations**: Direct integrations with support systems

## 👤 Built By

**Arjun Acharya x Cursor**

- LinkedIn: [linkedin.com/in/arjunacharya10/](https://linkedin.com/in/arjunacharya10/)
- GitHub: [github.com/arjunacharya10/](https://github.com/arjunacharya10/)

## License

Copyright 2024, Cloudflare. Apache 2.0 licensed. See individual component LICENSE files for details.

## Acknowledgments

Built with:
- [Cloudflare Workers](https://workers.cloudflare.com/)
- [Cloudflare Workflows](https://developers.cloudflare.com/workflows/)
- [Cloudflare AI](https://developers.cloudflare.com/workers-ai/)
- [Cloudflare D1](https://developers.cloudflare.com/d1/)
- [Cloudflare R2](https://developers.cloudflare.com/r2/)
- [Next.js](https://nextjs.org/)
- [OpenNext.js](https://opennext.js.org/)

---

**Note**: This is a prototype demonstration of Cloudflare's serverless platform capabilities, showcasing how to build a complete data pipeline with AI processing and visualization entirely on the edge.
