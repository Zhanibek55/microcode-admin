# 🛠️ MicroCode Admin Panel

> **Administrative dashboard for managing the AI-powered micro-automation platform**

## 📖 Overview

This is the administrative dashboard for MicroCode, providing comprehensive management tools for monitoring users, tasks, payments, system health, and business analytics.

## 🏗️ Architecture

### Technology Stack
- **Framework**: Next.js 14 with App Router
- **Styling**: Tailwind CSS + shadcn/ui components
- **Charts**: Recharts / Chart.js
- **Data Tables**: TanStack Table
- **State Management**: Zustand
- **Authentication**: Admin-specific JWT tokens
- **Real-time Updates**: WebSockets / Server-Sent Events

### Core Features
- **User Management**: View, edit, suspend user accounts
- **Task Monitoring**: Real-time task status and analytics
- **Payment Oversight**: Transaction monitoring and refunds
- **System Health**: Performance metrics and alerts
- **Business Analytics**: Revenue, conversion, usage statistics
- **Content Management**: Update pricing, task types, features
- **Support Tools**: Customer service integration

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- npm or yarn
- Admin credentials
- Git

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/Zhanibek55/microcode-admin.git
cd microcode-admin
```

2. **Install dependencies**
```bash
npm install
# or
yarn install
```

3. **Environment variables**
```bash
cp .env.example .env.local
# Configure your admin environment variables
```

4. **Start development server**
```bash
npm run dev
# or
yarn dev
```

Access the admin panel at [http://localhost:3001](http://localhost:3001)

## 📁 Project Structure

```
microcode-admin/
├── app/                 # App Router pages
│   ├── dashboard/       # Main dashboard
│   ├── users/           # User management
│   ├── tasks/           # Task monitoring
│   ├── payments/        # Payment oversight
│   ├── analytics/       # Business analytics
│   ├── system/          # System health
│   └── settings/        # Admin settings
├── components/          # React components
│   ├── ui/              # shadcn/ui components
│   ├── charts/          # Chart components
│   ├── tables/          # Data table components
│   ├── forms/           # Admin forms
│   └── layout/          # Layout components
├── lib/                 # Utility libraries
├── hooks/               # Custom hooks
├── store/               # Zustand stores
├── types/               # TypeScript types
├── utils/               # Helper functions
└── tests/               # Test files
```

## 🎯 Key Features

### 📊 Dashboard Overview
- **Real-time Metrics**: Users, tasks, revenue
- **System Status**: API health, database status
- **Quick Actions**: Common administrative tasks
- **Alert Center**: System notifications and warnings

### 👥 User Management
- **User Directory**: Search, filter, sort users
- **User Profiles**: Detailed user information
- **Account Actions**: Suspend, activate, delete
- **Usage Analytics**: Per-user task statistics

### 📋 Task Management
- **Task Monitor**: Real-time task processing
- **Task History**: Complete task audit trail
- **Error Tracking**: Failed task analysis
- **Performance Metrics**: Success rates, timing

### 💳 Payment Administration
- **Transaction Log**: All payment records
- **Refund Processing**: Handle customer refunds
- **Payment Analytics**: Revenue tracking
- **Fraud Detection**: Suspicious activity alerts

### 📈 Analytics Dashboard
- **Revenue Metrics**: MRR, ARR, growth rates
- **User Analytics**: Registration, retention, churn
- **Task Performance**: Success rates, popular tasks
- **Conversion Funnel**: Landing → Registration → Payment

### ⚙️ System Administration
- **Health Monitoring**: Server status, response times
- **Configuration**: System settings and parameters
- **API Management**: Rate limits, access controls
- **Maintenance Mode**: System maintenance controls

## 🔐 Security Features

### Admin Authentication
- **Multi-factor Authentication**: Required for all admins
- **Role-based Access**: Different permission levels
- **Session Management**: Secure session handling
- **Audit Logging**: All admin actions logged

### Data Protection
- **Encrypted Communication**: HTTPS only
- **Data Anonymization**: PII protection features
- **Access Controls**: Granular permissions
- **Compliance Tools**: GDPR compliance features

## 📊 Analytics & Reporting

### Business Intelligence
- **Revenue Dashboard**: Real-time revenue tracking
- **User Behavior**: Detailed usage analytics
- **Performance KPIs**: System performance metrics
- **Custom Reports**: Exportable business reports

### Real-time Monitoring
- **Live Task Processing**: Watch tasks execute
- **System Alerts**: Immediate issue notifications
- **Performance Graphs**: Real-time system metrics
- **Error Tracking**: Live error monitoring

## 🧪 Testing

```bash
# Run unit tests
npm run test

# Run E2E tests
npm run test:e2e

# Run tests with coverage
npm run test:coverage
```

## 🚀 Deployment

### Production Build
```bash
npm run build
npm start
```

### Docker
```bash
docker build -t microcode-admin .
docker run -p 3001:3000 microcode-admin
```

### Environment Configuration
```env
# API Configuration
NEXT_PUBLIC_API_URL=https://api.microcode.com
NEXT_PUBLIC_ADMIN_API_URL=https://admin-api.microcode.com

# Authentication
NEXTAUTH_SECRET=admin-secret-key
ADMIN_JWT_SECRET=super-secure-admin-secret

# Database Access
ADMIN_DATABASE_URL=postgresql://admin:password@localhost:5432/microcode_admin

# Monitoring
NEXT_PUBLIC_SENTRY_DSN=your-sentry-dsn
NEXT_PUBLIC_POSTHOG_KEY=your-posthog-key
```

## 👤 Admin Roles & Permissions

### Super Admin
- Full system access
- User management
- System configuration
- Financial operations

### Operations Admin
- Task monitoring
- User support
- Performance monitoring
- Limited user actions

### Finance Admin
- Payment oversight
- Refund processing
- Financial reporting
- Revenue analytics

### Support Admin
- Customer support tools
- User communication
- Issue resolution
- Limited user modifications

## 📱 Mobile Optimization

While primarily designed for desktop use, the admin panel includes:
- **Responsive Design**: Mobile-friendly layouts
- **Touch Interactions**: Mobile gesture support
- **Progressive Enhancement**: Core features work on mobile
- **Quick Actions**: Mobile-optimized common tasks

## 📝 Development Roadmap

See the main [EXECUTION_PLAN.md](https://github.com/Zhanibek55/microcode-docs/blob/main/EXECUTION_PLAN.md) for the complete development roadmap.

### Current Phase: Advanced Features (Weeks 9-10)
- [x] Repository setup
- [ ] Admin panel foundation
- [ ] User management interface
- [ ] Task monitoring dashboard
- [ ] Analytics integration
- [ ] System health monitoring

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for admin functionality
5. Submit a pull request

### Security Guidelines
- Never commit admin credentials
- Follow principle of least privilege
- Implement proper error handling
- Add comprehensive audit logging

## 📄 License

This project is part of the MicroCode platform. See the main repository for license details.

## 🔗 Related Repositories

- **[microcode-api](https://github.com/Zhanibek55/microcode-api)** - FastAPI backend service
- **[microcode-frontend](https://github.com/Zhanibek55/microcode-frontend)** - Next.js web application  
- **[microcode-docs](https://github.com/Zhanibek55/microcode-docs)** - Project documentation

---

*Built with ❤️ for managing automation platforms at scale.*