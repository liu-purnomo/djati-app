<img src="banner.png" width="100%"> </img>
<br>

<div align="center">

# DJATI - Mining Management Systems

<img src="./assets/icons/png/512x512.png" alt="Djati" width="200"/>

### Mining Management Systems

[![Version](https://img.shields.io/badge/version-0.23.0-blue.svg)](https://github.com/liu-purnomo/djati)
[![Next.js](https://img.shields.io/badge/Next.js-16.0-black)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)](https://www.typescriptlang.org/)
[![Node](https://img.shields.io/badge/Node-18+-green.svg)](https://nodejs.org/)
[![Prisma](https://img.shields.io/badge/Prisma-6.17-2D3748)](https://www.prisma.io/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/liu-purnomo/djati/blob/main/LICENSE)

**A comprehensive mining management system built with modern web technologies**

[Features](#-features) • [Tech Stack](#️-tech-stack) • [Installation](#-installation) • [Documentation](#-documentation) • [Contributing](#-contributing)

</div>

---

## 📖 About

DJATI is a comprehensive **Mining Management System** built with modern web technologies. It provides end-to-end solutions for managing mining operations, including supply chain management, asset tracking, inventory control, and administrative workflows.

### Key Capabilities

- **Supply Chain Management (SCM)**: Complete procurement workflow with PR, PO, MR, WO, GR, and GI modules
- **Asset Management**: Track and manage mining assets with classification, models, and status monitoring
- **Inventory Control**: Real-time inventory tracking with item categorization and unit conversion
- **User & Access Management**: Role-based access control with granular permissions
- **Document Management**: Centralized document handling with approval workflows
- **Project Management**: Multi-project support with employee and associate tracking
- **Notification System**: Real-time notifications for important events and approvals
- **Activity Logging**: Comprehensive audit trail for all system activities

### Why DJATI?

- **Modern Tech Stack**: Built with Next.js 14, TypeScript, and Prisma ORM
- **Production Ready**: Comprehensive authentication, authorization, and security features
- **Scalable Architecture**: Clean code structure with modular components
- **Type-Safe**: Full TypeScript implementation for better developer experience
- **Real-time Updates**: React Query for efficient data fetching and caching
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Multilingual Support**: i18next integration for internationalization

---

## ✨ Features

### Supply Chain Management (SCM)
- **Purchase Requisition (PR)**: Create and manage purchase requests
- **Purchase Order (PO)**: Generate and track purchase orders
- **Material Request (MR)**: Handle material requisitions
- **Work Order (WO)**: Manage work orders and assignments
- **Goods Receipt (GR)**: Record incoming inventory
- **Goods Issue (GI)**: Track outgoing materials
- **Vendor Management**: Maintain vendor database and relationships
- **Item Master**: Comprehensive item catalog with categories and conversions

### Asset Management
- **Asset Tracking**: Monitor all company assets
- **Asset Classification**: Organize assets by categories
- **Asset Models**: Define asset specifications and models
- **Status Monitoring**: Real-time asset status updates
- **Maintenance History**: Track asset maintenance and repairs

### Administration
- **User Management**: Create and manage user accounts
- **Role-Based Access Control (RBAC)**: Granular permission system
- **Department Management**: Organize users by departments
- **Project Management**: Multi-project support
- **Activity Logs**: Complete audit trail
- **Document Types**: Configurable document categories

### Company Management
- **Employee Directory**: Manage employee information
- **Associate Management**: Track business associates
- **Project Assignment**: Assign resources to projects
- **Company Profile**: Organization settings

### Security & Authentication
- **NextAuth Integration**: Secure authentication system
- **Google OAuth**: Single sign-on support
- **Session Management**: Secure session handling
- **Password Reset**: Self-service password recovery

---

## 🛠️ Tech Stack

### Frontend
- **Next.js 14**: React framework with App Router
- **TypeScript**: Type-safe development
- **Tailwind CSS**: Utility-first CSS framework
- **Mantine UI**: Component library
- **Mantine React Table**: Data table component
- **Redux Toolkit**: State management
- **React Query**: Server state management
- **Formik + Yup**: Form handling and validation
- **SweetAlert2**: Beautiful alerts and modals

### Backend
- **Next.js API Routes**: Serverless API endpoints
- **NextAuth**: Authentication solution
- **Prisma ORM**: Database toolkit
- **PostgreSQL**: Primary database
- **Nodemailer**: Email functionality

### Development Tools
- **ESLint**: Code linting
- **TypeScript**: Static type checking
- **Prisma Studio**: Database management UI

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js**: Version 18 or higher
- **npm** or **yarn**: Package manager
- **PostgreSQL**: Version 12 or higher
- **Git**: Version control

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/liu-purnomo/djati.git
cd djati
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Setup

Create a `.env` file in the root directory with the following variables:

```env
# Environment
NODE_ENV="development"

# Base URL
NEXT_PUBLIC_BASE_URL="http://localhost:4000"

# Database
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/djati"

# NextAuth
NEXTAUTH_SECRET="your-secret-key-here"
NEXTAUTH_URL="http://localhost:4000"

# Google OAuth (Optional)
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"

# File Upload (Optional)
NEXT_PUBLIC_API_UPLOAD_URL="your-upload-url"
NEXT_PUBLIC_API_UPLOAD_TOKEN_KEY="your-upload-token"

# SMTP - Email Configuration
SMTP_EMAIL="your-email@gmail.com"
SMTP_PASSWORD="your-app-password"
SMTP_FROM="Your Name <your-email@gmail.com>"

# Storage API (Optional)
STORAGE_BASE_URL="your-storage-url"
STORAGE_SECRET_KEY="your-storage-key"
STORAGE_ORIGIN="your-origin-url"
STORAGE_BUCKET_NAME="your-bucket-name"
```

### 4. Database Setup

```bash
# Run database migrations
npx prisma migrate dev

# Generate Prisma Client
npx prisma generate

# Seed the database with initial data
npm run db:seed
```

### 5. Run Development Server

```bash
npm run dev
```

The application will be available at [http://localhost:4000](http://localhost:4000)

### 6. Default Login Credentials

After seeding, you can login with:
- **Email**: `hi@liupurnomo.com`
- **Password**: `SuperAdmin123!`

**Important**: Change the password immediately after first login!

---

## 📜 Available Scripts

```bash
# Development
npm run dev              # Start development server on port 4000
npm run dev:public       # Start dev server accessible on network (0.0.0.0)

# Production
npm run build            # Build for production
npm start                # Start production server on port 4000

# Database
npm run db:seed          # Seed database with initial data
npm run db:reset         # Reset database and re-seed (WARNING: Deletes all data!)

# Utilities
npm run lint             # Run ESLint
npm run init             # Pull latest, install deps, migrate, and generate Prisma
npm run closed           # Quick commit and push to main branch
```

---

## 🚢 Deployment

### Build for Production

```bash
# Build the application
npm run build

# Start production server
npm start
```

### Deployment Platforms

DJATI can be deployed on various platforms:

#### Vercel (Recommended for Next.js)
1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`
3. Configure environment variables in Vercel dashboard

#### Traditional Hosting (VPS/Dedicated Server)
```bash
# On your server
git clone https://github.com/liu-purnomo/djati.git
cd djati
npm install
npm run build
npm start
```

**Note**: Make sure to use a process manager like PM2 for production:
```bash
npm install -g pm2
pm2 start npm --name "djati" -- start
pm2 save
pm2 startup
```

### Environment Variables

Ensure all required environment variables are set in production:

```env
NODE_ENV="production"
NEXT_PUBLIC_BASE_URL="https://your-domain.com"
DATABASE_URL="postgresql://user:password@host:5432/djati_prod"
NEXTAUTH_SECRET="strong-random-secret-here"
NEXTAUTH_URL="https://your-domain.com"
```

### Database Migration

For production database setup:

```bash
# Run migrations
npx prisma migrate deploy

# Generate Prisma Client
npx prisma generate

# Seed initial data (first time only)
npm run db:seed
```

### Security Checklist

- [ ] Change default SUPER_ADMIN password
- [ ] Use strong `NEXTAUTH_SECRET`
- [ ] Enable HTTPS/SSL
- [ ] Set up database backups
- [ ] Configure firewall rules
- [ ] Use environment variables for secrets
- [ ] Enable rate limiting
- [ ] Set up monitoring and logging

---

## 🤝 Contributing

We welcome contributions from the community! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Contribution Guidelines

- Follow the existing code style
- Write meaningful commit messages
- Add tests for new features
- Update documentation as needed
- Ensure all tests pass before submitting PR

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 👥 Team

### Development Team

- **Lead Developer**: Liu Purnomo
  - Email: [liu@drone.co.id](mailto:liu@drone.co.id)
  - GitHub: [@liu-purnomo](https://github.com/liu-purnomo)
  - Organization: PT. Arta Daya Taruna

---

## 🗺️ Roadmap

### Current Version (0.7.1)
- ✅ Supply Chain Management (SCM) modules
- ✅ Asset Management system
- ✅ User & Role management
- ✅ Authentication & Authorization
- ✅ Notification system
- ✅ Activity logging
- ✅ Documentation system

### Upcoming Features
- [ ] Dashboard analytics and reporting
- [ ] Excel import/export improvements
- [ ] Mobile app (React Native)
- [ ] Advanced approval workflows
- [ ] Real-time collaboration features
- [ ] Integration APIs for third-party systems
- [ ] Enhanced reporting and analytics
- [ ] Automated backup system

### Future Enhancements
- [ ] AI-powered insights and predictions
- [ ] Blockchain integration for supply chain tracking
- [ ] Advanced data visualization
- [ ] Multi-tenancy support
- [ ] Offline mode support
- [ ] Advanced search with filters

---

## 📚 Documentation

For detailed documentation, visit:
- **Main Documentation**: [https://djati.net/docs](https://djati.net/docs)
- **API Documentation**: Available in-app at `/docs`
- **Database Schema**: See [prisma/README.md](prisma/README.md)

### Quick Links
- [Installation Guide](#-installation)
- [Deployment Guide](#-deployment)
- [Contributing Guidelines](#-contributing)
- [Database Seeding](prisma/README.md)

---

## ❓ FAQ

### How do I reset my password?
Use the "Forgot Password" link on the login page. You'll receive a password reset link via email.

### How do I add new users?
1. Login as SUPER_ADMIN
2. Navigate to Admin > User Management
3. Click "Add User" and fill in the required information

### Where can I find detailed documentation?
Visit [https://djati.net/docs](https://djati.net/docs) or access the in-app documentation at `/docs`

### How do I get support?
- Email: [liu@drone.co.id](mailto:liu@drone.co.id)
- GitHub Issues: [Report an issue](https://github.com/liu-purnomo/djati/issues)

---

## 🙏 Acknowledgments

Special thanks to these amazing open-source projects:

- [Next.js](https://nextjs.org/) - The React Framework
- [Prisma](https://www.prisma.io/) - Next-generation ORM
- [NextAuth.js](https://next-auth.js.org/) - Authentication for Next.js
- [Mantine](https://mantine.dev/) - React Components Library
- [Tailwind CSS](https://tailwindcss.com/) - CSS Framework
- [React Query](https://tanstack.com/query) - Data Fetching Library
- [Redux Toolkit](https://redux-toolkit.js.org/) - State Management
- [TypeScript](https://www.typescriptlang.org/) - JavaScript with Types

---

## 📞 Support

Need help? Have questions?

- 📧 Email: [liu@drone.co.id](mailto:liu@drone.co.id)
- 📖 Documentation: [https://djati.net/docs](https://djati.net/docs)
- 🐛 Issues: [GitHub Issues](https://github.com/liu-purnomo/djati/issues)

---

<div align="center">

**Made with ❤️ for the Mining Management Systems**

© 2025 Djati - PT. Arta Daya Taruna. All rights reserved.

[Website](https://drone.co.id) • [GitHub](https://github.com/liu-purnomo/djati) • [Support](mailto:liu@drone.co.id)

</div>