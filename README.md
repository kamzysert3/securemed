# 🔐 SecureMed: Blockchain-Powered Healthcare Platform

> **Your Health, Secured by Blockchain**

SecureMed is a decentralized platform that enables patients to securely store, share, and manage medical records using blockchain technology. Built on BlockDAG, it puts privacy and security at the forefront of healthcare.

---

## 🌟 Overview

SecureMed empowers patients with complete control over their medical data. Using blockchain technology and cryptographic keys, patients can:

- **Store** medical records securely on a decentralized network
- **Share** access with doctors and healthcare providers selectively
- **Audit** every access with immutable transaction records
- **Control** permissions with granular access management

Doctors gain instant access to authorized records with verifiable authenticity. Admins maintain oversight while respecting patient privacy through decentralized verification.

---

## ✨ Key Features

### 🩺 Patient Features
- **Secure Record Storage**: Medical records encrypted and stored on BlockDAG
- **Wallet Integration**: Connect via MetaMask for secure authentication
- **Selective Sharing**: Grant time-limited access to specific doctors
- **Access Management**: View, extend, or revoke doctor permissions anytime
- **Audit Trail**: Complete history of who accessed what and when
- **Transaction Verification**: View blockchain proof of storage

### 👨‍⚕️ Doctor Features
- **Authorized Access**: View patient records only when granted permission
- **Blockchain Verification**: Confirm record authenticity via BlockDAG
- **Professional Verification**: Get verified badge for healthcare credentials
- **Patient Profiles**: Quick access to patient information and history

### 🛡️ Admin Features
- **Doctor Verification**: Approve/reject healthcare professionals
- **Access Auditing**: Monitor all record access and transactions
- **Compliance Monitoring**: Track suspicious activities
- **System Oversight**: Manage platform governance

---

## 🎨 Design System

### Color Palette
- **Primary Teal**: `#00BFA6` – Trust, healthcare, security
- **Deep Blue**: `#002B5B` – Authority, stability
- **Light Gray**: `#F5F7FA` – Clean backgrounds
- **White**: `#FFFFFF` – Clarity, minimalism

### Typography
- **Primary Font**: Inter or Poppins
- **Weight Distribution**: 400 (Regular), 500 (Medium), 600 (Semibold), 700 (Bold)
- **Responsive Sizing**: 12px to 48px scale

### Design Elements
- **Border Radius**: 2xl (16px) for cards and inputs
- **Shadow Style**: Soft shadows (0 2px 8px rgba) for depth
- **Layout**: 12-column responsive grid
- **Spacing**: Generous padding (16px, 24px, 32px base units)

### Component Library
- Reusable button variants (Primary, Secondary, Danger)
- Modal system with overlay
- Status chips (Active, Expired, Verified, Revoked)
- Data tables with filtering
- Form components with validation feedback

---

## 📱 User Interface Screens

### 👤 Patient Screens

#### 1. Landing Page / Role Selection
- **Hero Section**: "Your Health, Secured by Blockchain"
- **Call-to-Action**: "Sign In as Patient" / "Sign In as Doctor"
- **Subtext**: "Store and share medical records with full privacy"
- **Visual**: Blockchain illustrations, lock icons, security indicators

#### 2. Patient Login & Wallet Connection
- Email + Password authentication form
- "Connect Wallet" button (MetaMask integration)
- Side panel with blockchain security visualization
- Password recovery link

#### 3. Patient Dashboard
- **Top Navigation**: Profile avatar, Wallet ID, Notifications
- **Action Buttons**: Upload Record, Share Access, View History
- **Summary Cards**: 
  - Total Records Stored
  - Active Access Permissions
  - Recent Activity Timeline
  - Last Access Timestamp

#### 4. Upload Medical Record
- **Dropzone**: Drag-and-drop file upload with icon
- **Form Fields**:
  - Record Type (Diagnosis, Lab Results, Prescription, etc.)
  - Hospital/Clinic Name
  - Date of Record
- **Encryption Status**: Progress indicator
- **Primary Action**: "Encrypt & Store on Blockchain"

#### 5. Upload Confirmation Modal
- Success message with checkmark animation
- Transaction hash display (copyable)
- "View on BlockDAG Explorer" link
- "Return to Dashboard" / "Upload Another" buttons

#### 6. Grant Access Screen
- **Doctor Selection**: Dropdown with verified badge indicators
- **Access Duration**: 
  - Quick options: 24h, 48h, 7 days
  - Custom date picker
- **Record Selection**: Choose which records to share
- **Primary Action**: "Generate Access Key"
- **Preview**: Shows doctor verification status

#### 7. Access Management Page
- **Table Columns**: Doctor Name, Hospital, Access Granted, Expires, Status
- **Status Tags**: Active (green), Expired (gray), Revoked (red)
- **Actions**: Revoke Access, Extend Access, View Activity
- **Filters**: Sort by status, date, doctor name

#### 8. Audit Trail / Access History
- **Table Columns**: 
  - Doctor Name / ID
  - Timestamp
  - Action (Viewed, Granted, Revoked, Verified)
  - Transaction Hash
  - Duration
- **Status Chips**: Color-coded action types
- **Filters**: Date range, action type, doctor
- **Export Option**: Download audit log

### 👨‍⚕️ Doctor Screens

#### 1. Doctor Login & Verification
- Email + Password login form
- "Connect Wallet" option
- **Verification Status Banner**: 
  - Pending: "Awaiting admin verification"
  - Approved: "Verified professional" with badge
  - Rejected: "Verification declined"

#### 2. Doctor Dashboard
- **Summary Cards**:
  - Patients with Active Access
  - Recent Records Viewed
  - Professional Verification Status
  - Access Requests (if any)
- **Quick Actions**: 
  - View Granted Records
  - Request Patient Access
  - Update Profile

#### 3. View Patient Record Screen
- **Patient Sidebar**:
  - Patient name (anonymized option)
  - Age / Date of Birth
  - Current Medications
  - Known Allergies (if shared)
- **Record Preview Card**: 
  - Record type badge
  - Date of record
  - Hospital/source
  - Preview/expand button
- **Action Buttons**: 
  - "Verify Record on Blockchain"
  - "Print Record"
  - Download (if permitted)

#### 4. Blockchain Verification Modal
- **Title**: "Record Authenticity Verified via BlockDAG"
- **Details**:
  - Record ID (hash)
  - Upload Timestamp
  - Patient Wallet Address (partial)
  - Transaction Hash (clickable)
  - Block Number
- **Verification Status**: ✅ Verified & Immutable
- **Action**: "View Full Transaction"

#### 5. Doctor Profile Page
- **Profile Information**:
  - Name, specialty, license number
  - Wallet address
  - Verification badge with date
  - Linked hospital/clinic
- **Statistics**:
  - Patients accessed
  - Total records viewed
  - Average access duration
- **Edit Profile Button**: Update specialty, contact info

### 🛡️ Admin Screens

#### 1. Admin Dashboard
- **Tab Navigation**: Pending Verifications, Verified Doctors, Audit Logs, System Health
- **Summary Cards**:
  - Total Verified Doctors
  - Pending Verification Requests
  - Access Events (24h)
  - Flagged Activities (suspicious behavior)
- **Recent Activity Table**: Latest verifications, access grants, revocations

#### 2. Doctor Verification Panel
- **Verification Request Table**:
  - Doctor Name, Email, License Number
  - Hospital/Clinic
  - Application Date
  - Status: Pending
- **Actions**: Approve, Reject, Request More Info buttons
- **Approval Modal**:
  - Confirmation message
  - Verification details pre-filled
  - "Confirm Verification" button
- **Rejection Modal**:
  - Reason dropdown (Invalid credentials, License expired, etc.)
  - Custom notes field
  - "Reject & Notify" button

#### 3. Access Audit Log Viewer
- **Table Columns**:
  - Doctor Wallet ID
  - Patient Wallet ID (anonymized)
  - Record Type
  - Timestamp
  - Action (View, Grant, Revoke, Verify)
  - Duration (if applicable)
  - Transaction Hash
- **Filters**:
  - Date range picker
  - User type (Doctor, Patient, Admin)
  - Action type
  - Search by wallet ID
- **Export Options**: CSV, JSON, PDF

---

## 🏗️ Technical Architecture

### Frontend Stack
- **Framework**: Next.js 14+ with TypeScript
- **Styling**: TailwindCSS + custom design tokens
- **State Management**: Redux or Zustand
- **Wallet Integration**: ethers.js + MetaMask provider
- **UI Components**: Custom component library with shadcn/ui base

### Backend Requirements
- **Blockchain**: BlockDAG integration
- **Smart Contracts**: Patient, Doctor, Admin verification contracts
- **API**: RESTful API for wallet verification, record metadata
- **Authentication**: JWT + signature verification

### Database
- Off-chain storage for metadata (Hospital names, timestamps, doctor info)
- Blockchain for record hashes and access logs
- IPFS for encrypted record storage

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn package manager
- MetaMask extension (for development)
- BlockDAG testnet access

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/securemed.git
cd securemed

# Install dependencies
npm install

# Create environment variables
cp .env.example .env.local

# Configure your blockchain RPC endpoint and contract addresses
# Edit .env.local with your BlockDAG testnet details
```

### Development Server

```bash
npm run dev
# or
yarn dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
npm run build
npm start
```

---

## 📁 Project Structure

```
securemed/
├── pages/
│   ├── _app.tsx              # Next.js app wrapper
│   ├── _document.tsx         # HTML document setup
│   ├── index.tsx             # Landing page
│   ├── auth/                 # Authentication pages
│   ├── patient/              # Patient screens
│   ├── doctor/               # Doctor screens
│   ├── admin/                # Admin screens
│   └── api/                  # Backend API routes
├── components/
│   ├── Layout/               # Header, navigation, footer
│   ├── Auth/                 # Login, wallet connection
│   ├── Patient/              # Patient-specific components
│   ├── Doctor/               # Doctor-specific components
│   ├── Common/               # Reusable components (buttons, modals, tables)
│   └── Design/               # Design tokens, theme
├── styles/
│   └── globals.css           # TailwindCSS & global styles
├── public/                   # Static assets
├── utils/
│   ├── blockchain.ts         # BlockDAG integration
│   ├── wallet.ts             # MetaMask helpers
│   └── api.ts                # API client
└── types/                    # TypeScript interfaces
```

---

## 🔐 Security Considerations

- **Private Keys**: Never stored server-side; users manage via MetaMask
- **Record Encryption**: Client-side encryption before blockchain storage
- **Access Control**: Smart contracts enforce permissions
- **Audit Trail**: Immutable blockchain records of all access
- **Signature Verification**: All actions require wallet signature

---

## 🤝 Contributing

We welcome contributions! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License – see LICENSE file for details.

---

## 📞 Support & Contact

- **Documentation**: [docs.securemed.io](https://docs.securemed.io)
- **Issues**: GitHub Issues
- **Email**: support@securemed.io
- **Discord**: [Join our community](https://discord.gg/securemed)

---

## 🙏 Acknowledgments

- Built on [BlockDAG](https://blockdag.io/) technology
- Design inspired by Apple Health, Notion, and Coinbase
- Community support and feedback

---

**Made with ❤️ for secure, decentralized healthcare.**
