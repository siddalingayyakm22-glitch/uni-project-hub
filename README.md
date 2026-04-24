# 🎓 UniProjectHub — AI-Powered University Project Advisor

A web platform where any university student (any branch, any year, any language) gets personalized project ideas, complete roadmaps, AI-powered guidance, and starter source code — all in one place.

---

## ✨ Features

- 🤖 **AI Recommendations** — GPT-4o-mini generates custom project ideas based on your profile
- 💬 **AI Chat Advisor** — Real-time streaming chat for project guidance
- 💻 **AI Code Generation** — Generate complete, commented code for any module
- 🔍 **Browse 500+ Projects** — Filter by branch, language, difficulty, scope
- 📋 **5-Step Intake Form** — Collects branch, year, skill level, language, subjects
- 🌐 **All Languages** — Python, Java, C, C++, JavaScript + any custom language
- 📄 **Offline Mode** — Works without API key using curated recommendations
- 🌙 **Dark Mode** — Beautiful dark UI with smooth animations
- 📱 **Mobile Responsive** — Works on all screen sizes

---

## 🚀 Quick Start

### 1. Install dependencies
```bash
npm install
```

### 2. Set up environment variables
```bash
# Copy the example and fill in your values
# Edit .env.local with your API keys
```

### 3. Get your API keys (optional but recommended)

**OpenAI API Key** (for AI features):
- Go to [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
- Create a new key
- Add to `.env.local` as `OPENAI_API_KEY`
- New accounts get $5 free credit — enough for thousands of requests

**MongoDB URI** (for saving user data):
- Go to [mongodb.com/atlas](https://mongodb.com/atlas)
- Create a free cluster
- Get connection string
- Add to `.env.local` as `MONGODB_URI`

> **Note:** The platform works without any API keys in offline mode — you still get curated project recommendations and pre-written AI responses.

### 4. Run the development server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📁 Project Structure

```
uni-project-hub/
├── app/
│   ├── page.tsx              # Landing page
│   ├── intake/page.tsx       # 5-step intake form
│   ├── ideas/page.tsx        # AI-powered project recommendations
│   ├── project/[id]/page.tsx # Full project detail page
│   ├── browse/page.tsx       # Browse all projects with filters
│   ├── chat/page.tsx         # AI chat advisor (streaming)
│   ├── profile/page.tsx      # User profile & saved projects
│   ├── login/page.tsx        # Login page
│   ├── signup/page.tsx       # Signup page
│   └── api/
│       ├── chat/route.ts         # AI chat API (streaming)
│       ├── recommend/route.ts    # AI recommendation engine
│       └── generate-code/route.ts # AI code generation
├── components/
│   └── Navbar.tsx            # Navigation bar
├── lib/
│   ├── mongodb.ts            # MongoDB connection
│   ├── openai.ts             # OpenAI client + system prompts
│   └── projectsData.ts       # Project database + recommendation engine
├── models/
│   ├── Project.ts            # MongoDB project schema
│   └── User.ts               # MongoDB user schema
└── .env.local                # Environment variables (never commit!)
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS v4 |
| Animations | Framer Motion |
| Icons | Lucide React |
| Database | MongoDB + Mongoose |
| AI | OpenAI GPT-4o-mini |
| Auth | NextAuth.js |
| Deployment | Vercel (frontend) + Render (backend) |

---

## 🤖 AI Features Explained

### 1. Smart Recommendations (`/api/recommend`)
- Sends student profile to GPT-4o-mini
- Gets 3 creative, tailored project ideas
- Falls back to curated static database if AI unavailable

### 2. Streaming Chat (`/api/chat`)
- Real-time streaming responses from GPT-4o-mini
- Project context injected into system prompt
- Falls back to pre-written responses if AI unavailable

### 3. Code Generation (`/api/generate-code`)
- Generates complete, commented code for any module
- Supports any programming language
- Includes setup instructions and TODO comments

---

## 🌐 Deployment

### Deploy to Vercel (free)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Add environment variables in Vercel dashboard
```

### Deploy to Render (backend)
- Connect your GitHub repo to Render
- Set environment variables in Render dashboard
- Deploy as a Web Service

---

## 📸 Screenshots

| Page | Description |
|------|-------------|
| Landing | Hero section with features and stats |
| Intake Form | 5-step form with progress indicator |
| Ideas Page | AI-generated project cards |
| Project Detail | Full plan, tech stack, code, timeline |
| AI Chat | Real-time streaming chat interface |
| Browse | Filterable project grid |

---

## 🔮 Future Scope

- [ ] Multi-language UI (Hindi, Tamil, Telugu)
- [ ] Mobile app (React Native)
- [ ] Team collaboration features
- [ ] Project showcase gallery
- [ ] Professor portal
- [ ] PDF export
- [ ] Email/SMS deadline reminders
- [ ] Resume builder from completed projects

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

Built with ❤️ for university students everywhere.
