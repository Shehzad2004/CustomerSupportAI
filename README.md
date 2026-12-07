src/
├── assets/              # Generated studio portraits and visual backdrops
├── components/
│   ├── chat/            # Formatted AI message renderer
│   ├── common/          # BrandLogo, StatusIndicator, ConfirmDialog, EmptyState, PageTransition
│   ├── layout/          # DashboardLayout, Sidebar, DashboardHeader, GlobalSearchModal
│   └── ui/              # shadcn/ui primitives (Button, Card, Dialog, Input, Select, Table, Tabs, etc.)
├── config/
│   └── apiConfig.ts     # Centralized backend URL & endpoint contracts
├── context/             # AuthContext & ThemeContext (Light/Dark mode)
├── data/                # Realistic SaaS demo datasets
├── hooks/               # Zustand workspace state store (useSupportStore)
├── lib/
│   ├── tfidfLogReg.ts   # In-browser TF-IDF + LogisticRegression inference engine
│   └── utils.ts         # Formatting and className utilities
├── model/
│   ├── complaint_model.txt
│   └── priority_model.txt
├── pages/               # Landing, Auth, Overview, AI Assistant, Conversations, Tickets, Customers, KB, Analytics, Insights, Settings
├── services/
│   ├── api.ts           # Base HTTP client for FastAPI integration
│   ├── supportModels.ts # Trained ML inference wrapper
│   ├── chatService.ts   # Complaint classification + grounded reply orchestration
│   ├── ticketService.ts
│   ├── analyticsService.ts
│   └── knowledgeService.ts
└── types/               # TypeScript domain interfaces
