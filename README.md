# 📄 AI PRD Drafting Assistant
**with LangGraph Multi-Agent Workflows**

🌐 **See the Live Application**: [https://ai-prd-drafting-assistant.vercel.app/](https://ai-prd-drafting-assistant.vercel.app/)

> **Transform GitHub issues and product ideas into structured, production-ready PRDs with AI agents. Collaborate with specialized agents for product scope, UX flows, risks, and edge cases—all in one document.** ⚡

---

## ✨ Features

### 🎯 **Core Functionality**
- 🤖 **Multi-Agent PRD Drafting** - Specialized agents collaborate on structured documents
- 🔗 **GitHub Issues Integration** - Import and reference issues directly in PRDs
- 📝 **Structured PRD Sections** - Problem, Goals, Non-goals, User Stories, Flows, Acceptance Criteria
- 🔄 **Review Loop** - Iterate on PRD sections with AI-powered refinement
- 📊 **Agent Timeline Visualization** - See how each LangGraph node contributes to your PRD
- 💬 **AI Chat Interface** - Ask questions and get clarifications on your PRD

### 🎨 **Beautiful UI/UX**
- ✨ **Modern 2025 Design** - Glassmorphism, gradients, micro-animations
- 🌙 **Dark/Light Mode** - Full theme support with smooth transitions
- 📱 **Fully Responsive** - Optimized for desktop, tablet, and mobile
- ♿ **Accessible** - WCAG AA compliant with keyboard navigation
- 🎯 **Intuitive Interface** - Clean, user-friendly design

### 📊 **Dashboard Features**
- 📈 **PRD Library** - View all your drafted PRDs in one place
- 🔍 **Project Management** - Organize PRDs by project and status
- 📝 **Version History** - Track changes and iterations
- 👥 **Collaboration** - Share PRDs with team members
- 🔄 **Real-Time Updates** - See PRD sections update as agents work

### 🚀 **Advanced Features**
- 🎯 **Custom Agents** - Create and configure specialized AI agents
- 📋 **PRD Templates** - Start with proven templates for different product types
- 🔗 **GitHub Integration** - Link PRDs to GitHub issues and repos
- 💾 **Persistent History** - All PRDs and conversations saved to database
- 🎚️ **Configurable** - Customize agent behavior, temperature, and prompts

---

## 🏗️ Tech Stack

### **Backend** 🐍
- **FastAPI** - Modern Python web framework
- **LangGraph** - Multi-agent orchestration framework
- **OpenAI API** - GPT-4 for PRD generation and refinement
- **Python 3.11+** - Latest features and performance

### **Frontend** ⚛️
- **Next.js 15.1** - React 19 with App Router
- **Tailwind CSS** - Utility-first styling
- **Framer Motion** - Smooth animations and transitions
- **Lucide Icons** - Modern icon set

### **Database & Cache** 💾
- **Supabase** - PostgreSQL with real-time capabilities (schema: `prd_drafter`)
- **Upstash Redis** - Serverless job queue & caching (prefix: `prd_drafter`)

### **External APIs** 🔌
- **GitHub Issues API** - Fetch and reference issues
- **GitHub OAuth 2.0** - Secure authentication

### **Deployment** 🚀
- **Vercel** - Frontend deployment
- **Railway** - Backend API deployment

---

### 🏠 Homepage
*Beautiful landing page showcasing the AI-powered PRD drafting workflow*

### 🎮 Playground
*Interactive interface with context panel, PRD editor, and agent timeline*

### 📊 Dashboard
*Comprehensive PRD library with project management and search*

---

## 📖 User Guide

### 🎮 Using the Playground

1. **Set Context**
   - 🔗 **Connect GitHub Repo** - Link your repository to import issues
   - 📋 **Select Issues** - Choose relevant GitHub issues to include
   - 📝 **Choose Template** - Start with a PRD template (optional)

2. **Draft Your PRD**
   - Type your product idea or problem statement
   - Click **"Draft PRD"** to start the AI agent workflow
   - Watch as specialized agents collaborate to create structured sections

3. **Review & Refine**
   - Review each section (Problem, Goals, User Stories, Flows, etc.)
   - Use the **Review Loop** to refine sections with feedback
   - Chat with AI agents to clarify or expand on sections

4. **Collaborate**
   - Share your PRD with team members
   - View version history and track changes
   - Export or download your PRD

### 📊 Using the Dashboard

1. **View PRD Library**
   - See all your drafted PRDs
   - Filter by project, status, or date
   - Search for specific PRDs

2. **Manage Projects**
   - Organize PRDs by project
   - Track project status and progress
   - Link PRDs to GitHub issues

3. **Customize Agents**
   - Create custom AI agents with specific configurations
   - Set agent prompts, temperature, and behavior
   - Use agents for specialized tasks

---

## 🎨 Customization

### Theme Options
- ☀️ **Light Mode** - Clean, bright interface (default)
- 🌙 **Dark Mode** - Easy on the eyes

### Agent Configuration
- **Model Selection** - Choose GPT-4 or other models
- **Temperature** - Control creativity vs. consistency
- **System Prompts** - Customize agent behavior
- **Custom Agents** - Create specialized agents for specific tasks

### PRD Templates
- **Standard PRD** - Classic product requirements document
- **Feature PRD** - Focused on specific features
- **Platform PRD** - For platform and infrastructure
- **Custom Templates** - Create your own templates

---

## 🏗️ Architecture

### LangGraph Workflow
1. **Intake Pains Node** - Reads GitHub issues and merges with user input
2. **Draft PRD Node** - Generates structured PRD sections
3. **Review Loop Node** - Applies reviewer feedback to refine PRD

### API Endpoints
- `POST /agent/run` - Start PRD generation workflow
- `GET /jobs/{id}` - Poll job status and results
- `GET /messages?projectId` - Fetch PRD history and messages
- `POST /agents` - Create custom agents
- `GET /agents` - List available agents

--

## 👨‍💻 Creator

**Created by Derril Filemon**

---

## 🙏 Acknowledgments

- **LangChain/LangGraph** - For multi-agent orchestration framework
- **OpenAI** - For GPT-4 API
- **Supabase** - For database & auth
- **Upstash** - For Redis caching
- **Railway** - For backend deployment
- **Vercel** - For frontend deployment
- **Next.js** - For the amazing React framework

---

## 📞 Support

- 🐛 **Issues**: [GitHub Issues](https://github.com/derril-tech/ai-prd-drafting-assistant/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/derril-tech/ai-prd-drafting-assistant/discussions)

---

<div align="center">

**⭐ Star this repo if you find it useful!**

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
