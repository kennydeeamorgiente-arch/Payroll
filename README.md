# JMM Pasokpay HRM & Payroll Mobile App

**JMM Pasokpay** is a modern, premium Human Resource Management (HRM) and Payroll solution designed for mobile-first workflows. It features a sleek "Ink Wash" (Teal Corporate) aesthetic with a high-performance Bento-style dashboard for both Administrators and Employees.

![App Preview](https://via.placeholder.com/800x400?text=JMM+Pasokpay+HRM+Mobile+App+Preview)

## 🚀 Key Features

### 🏢 Administrator / Owner Suite
- **Bento Dashboard**: At-a-glance overview of daily attendance (Present/Absent/Late).
- **Employee Management**: Comprehensive CRUD operations for workforce management (Add, Edit, View).
- **Payroll Management**: Interactive cut-off period selection and payroll run processing.
- **Attendance Overview**: Real-time monitoring of all employee clocking events with daily navigation.
- **Reporting**: Exportable CSV/Spreadsheet reports for attendance and payroll records.
- **Modern Settings**: Fully customized bottom-sheet modals for account and system configuration.

### 👤 Employee Self-Service
- **Live Time Clock**: Interactive state-machine clock (Clock In, Break, OT, Clock Out).
- **Attendance History**: Personal log of worked hours and attendance status.
- **Payslip History**: Digital access to historical payslips.
- **PDF Receipting**: Generate and share professional PDF payslip receipts natively.
- **Notifications**: Real-time alerts for payslips and clocking reminders via a sleek bottom-sheet modal.

## 🛠 Tech Stack
- **Framework**: [React Native](https://reactnative.dev/) (Expo)
- **State Management**: [Zustand](https://github.com/pmndrs/zustand)
- **Styling**: Vanilla StyleSheet (Custom Design System)
- **Navigation**: [React Navigation](https://reactnavigation.org/) (Stack + Bottom Tabs)
- **Icons**: [Feather Icons](https://feathericons.com/) (Expo Vector Icons)

## 📦 Installation & Setup

### Prerequisites
- [Node.js](https://nodejs.org/) (LTS)
- [Expo Go](https://expo.dev/client) app on your physical device (iOS/Android) or an Emulator.

### Getting Started
1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/JMM-PASOKPAY-PAYROLL.git
   cd JMM-PASOKPAY-PAYROLL
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the development server**:
   ```bash
   npx expo start
   ```

4. **Run the app**:
   - Scan the QR code with **Expo Go** on your phone.
   - Press `a` for Android Emulator.
   - Press `i` for iOS Simulator.

## 📂 Project Structure
```bash
src/
├── components/   # Shared reusable components
├── constants/    # App-wide constants (Clock states, labels)
├── navigation/   # Root, Admin, and Employee Navigators
├── screens/      # Feature-based screens (Admin/Employee split)
├── store/        # Zustand stores for Auth and Attendance
├── theme/        # Design system (Colors, Typography, Spacing)
└── utils/        # Helper functions
```

## 🛡 License
This project is licensed under the MIT License.

## 👥 Contributors
Developed with ❤️ by [Your Name/Company].
