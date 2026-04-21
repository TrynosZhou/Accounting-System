# Localized Accounting and Payroll System for African SMEs

A comprehensive, mobile-friendly **Accounting and Payroll Management System** tailored for Small and Medium Enterprises (SMEs) in Africa, with full compliance to local statutory and tax regulations.

## 📁 Project Structure

```
Accounting System/
├── backend/                    # Node.js + TypeScript backend
│   ├── src/
│   │   ├── entities/          # Database entities
│   │   ├── routes/            # API routes
│   │   ├── services/          # Business logic
│   │   ├── middleware/        # Middleware functions
│   │   ├── server.ts          # Application entry point
│   │   └── data-source.ts     # Database configuration
│   ├── package.json
│   ├── tsconfig.json
│   └── README.md
├── frontend/                   # Angular 17 frontend
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/    # UI components
│   │   │   ├── services/      # HTTP services
│   │   │   ├── models/        # TypeScript interfaces
│   │   │   ├── guards/        # Route guards
│   │   │   └── interceptors/  # HTTP interceptors
│   │   ├── environments/
│   │   └── styles.css
│   ├── package.json
│   ├── angular.json
│   └── tsconfig.json
├── README.md                   # This file
├── INSTALLATION.md             # Detailed installation guide
├── API_DOCUMENTATION.md        # API reference
├── QUICK_START.md              # Quick start guide
└── sample_data.sql             # Sample database data
```

## 🌟 Features

### Core Accounting Module
- ✅ General ledger management
- ✅ Income and expense tracking
- ✅ Configurable chart of accounts (local standards)
- ✅ Financial reports (Profit & Loss, Balance Sheet, Cash Flow)
- ✅ Transaction management with audit trail

### Payroll Management Module
- ✅ Employee registration and management
- ✅ Salary structure configuration (basic salary, allowances, deductions)
- ✅ Automated payroll processing (single or batch)
- ✅ PAYE calculation based on local tax bands
- ✅ NSSA and other statutory deductions support
- ✅ Net salary computation
- ✅ Monthly and annual payroll summaries

### Payslip Generation
- ✅ Automated payslip creation per payroll cycle
- ✅ Detailed breakdown (gross pay, deductions, net pay)
- ✅ Export payslips as PDF
- ✅ Employee self-service access to payslips

### Localization and Compliance
- ✅ Configurable local tax rules and statutory rates
- ✅ Support for country-specific payroll regulations (Zimbabwe, Kenya, Nigeria pre-configured)
- ✅ Audit-ready data storage
- ✅ Tax band configuration

### Reporting and Audit Support
- ✅ Export financial and payroll data (PDF, Excel, CSV ready)
- ✅ Statutory reports for tax authorities
- ✅ Payroll and accounting history logs
- ✅ Department-wise payroll summaries

### User Interface
- ✅ Mobile-friendly and responsive dashboards
- ✅ Role-based access (Administrator, Accountant, Auditor, Employee)
- ✅ Clear financial summaries and payroll insights
- ✅ Modern, intuitive UI with gradient designs

## 🛠️ Technology Stack

### Backend
- **Node.js** with **Express.js** (RESTful API architecture)
- **TypeScript** for type safety
- **TypeORM** for database management
- **PostgreSQL** database
- **JWT** for authentication
- **bcryptjs** for password hashing
- **PDFKit** for PDF generation

### Frontend
- **Angular 17** (Standalone components)
- **TypeScript**
- **RxJS** for reactive programming
- **Responsive CSS** with mobile-first design

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v18 or higher)
- **PostgreSQL** (v13 or higher)
- **npm** or **yarn**

## 🚀 Quick Start

### 1. Database Setup

```bash
# Create PostgreSQL database
createdb accounting_payroll_db
```

### 2. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Edit .env with your database credentials
# Update: DB_PASSWORD, JWT_SECRET

# Start development server
npm run dev
```

✅ Backend running at `http://localhost:3000`

### 3. Frontend Setup

Open a new terminal:

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Start development server
npm start
```

✅ Frontend running at `http://localhost:4200`

## 🎯 First Steps

1. **Open your browser**: Navigate to `http://localhost:4200`
2. **Register**: Click "Register" and create an admin account
3. **Seed Tax Config**: See QUICK_START.md for seeding tax configurations
4. **Add Employees**: Navigate to Employees → Add Employee
5. **Process Payroll**: Go to Payroll → Process Payroll
6. **View Reports**: Check Reports section for financial statements

## 👥 User Roles

The system supports four user roles:

1. **ADMIN** - Full system access
2. **ACCOUNTANT** - Accounting, payroll, and employee management
3. **AUDITOR** - Read-only access to financial data
4. **EMPLOYEE** - View personal payslips only

## 📊 Tax Configuration

Pre-configured tax rules for:
- 🇿🇼 **Zimbabwe**
- 🇰🇪 **Kenya**
- 🇳🇬 **Nigeria**

Custom configurations can be added through the API.

## 🔐 Security Features

- ✅ Password hashing with bcrypt
- ✅ JWT-based authentication
- ✅ Role-based access control (RBAC)
- ✅ HTTP-only secure tokens
- ✅ Input validation
- ✅ SQL injection protection (TypeORM)

## 📱 Key API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login

### Employees
- `GET /api/employees` - List employees
- `POST /api/employees` - Create employee

### Payroll
- `POST /api/payroll/process` - Process single payroll
- `POST /api/payroll/process-all` - Process batch payroll

### Reports
- `GET /api/reports/profit-loss` - P&L statement
- `GET /api/reports/balance-sheet` - Balance sheet
- `GET /api/reports/cash-flow` - Cash flow statement

**Full API Documentation**: See `API_DOCUMENTATION.md`

## 📚 Documentation

- **README.md** (this file) - Project overview
- **QUICK_START.md** - 5-minute quick start guide
- **INSTALLATION.md** - Detailed installation instructions
- **API_DOCUMENTATION.md** - Complete API reference
- **PROJECT_SUMMARY.md** - Feature overview and achievements
- **PRODUCTION_CHECKLIST.md** - Pre-deployment checklist
- **backend/README.md** - Backend-specific documentation
- **frontend/README.md** - Frontend-specific documentation

## 🧪 Testing

### Using Sample Data

Load sample data (chart of accounts, employees, tax config):

```bash
psql -U postgres -d accounting_payroll_db -f sample_data.sql
```

## 📦 Production Deployment

### Backend

```bash
cd backend

# Build
npm run build

# Set environment
export NODE_ENV=production

# Run with PM2
pm2 start dist/server.js --name accounting-api
pm2 save
```

### Frontend

```bash
cd frontend

# Build for production
npm run build

# Deploy dist/ folder to web server
```

See `PRODUCTION_CHECKLIST.md` for complete deployment guide.

## 🌍 Localization

To add a new country:
1. Create tax configuration via API
2. Define PAYE tax bands
3. Configure NSSA/pension rates
4. Set tax-free thresholds

## 📈 Project Statistics

- **Total Files**: 73+
- **Lines of Code**: 10,000+
- **API Endpoints**: 28+
- **Database Tables**: 7
- **User Roles**: 4
- **Pre-configured Countries**: 3

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

ISC License - Feel free to use this project for your organization.

## 💬 Support

For issues and questions:
- Review documentation files
- Check API documentation
- Create an issue in the repository

## 🙏 Acknowledgments

Built with ❤️ for African SMEs to streamline their accounting and payroll processes while ensuring local compliance.

---

## 🎊 Quick Commands Summary

```bash
# Backend
cd backend
npm install
npm run dev

# Frontend  
cd frontend
npm install
npm start

# Database
createdb accounting_payroll_db
psql -U postgres -d accounting_payroll_db -f ../sample_data.sql
```

---

**Note:** This system is designed to be compliant with local regulations, but we recommend consulting with local tax authorities and accountants to ensure full compliance for your specific use case.
