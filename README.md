# Library Work Automate

## Project Overview
**Library Work Automate** - A comprehensive library management system with GPS-based attendance, QR code verification, seat booking, and payment tracking.

## Key Features

### 1. Login System
- **Owner Login**: Admin access with password protection (Mobile: 6201530654, Password: Avinash)
- **Student Login**: Students login with mobile number and auto-generated password

### 2. Student Management
- Add, Edit/Replace, Remove students
- Auto-generate passwords (name + mobile)
- Comprehensive student data tracking
- PDF download functionality

### 3. Seat & Shift Management
- **Graph View**: Visual seat map with 4 shifts per seat
  - Shift 1: 6AM-10AM
  - Shift 2: 10AM-2PM
  - Shift 3: 2PM-6PM
  - Shift 4: 6PM-10PM
- **WOW View**: Seat allocation details with custom payment rates
- Manual booking with "Seat.Shift" notation
- Admin control to adjust total seats (default: 50)

### 4. Advanced Payment System
- **P Details**: Monthly payment marking with full/partial payment support
- **Pay Details**: Due payment tracking with reminder amounts
- Custom rate override per student
- Fixed total payment option
- Payment history with timestamps

### 5. GPS + QR Code Attendance
- **Geo-fencing**: 20-meter radius check
- **QR Scanner**: Verification after location check
- IN/OUT time tracking
- Monthly calendar view with present/absent status
- Attendance summary and detailed logs

### 6. Settings & QR Management
- GPS location setup for library
- Dynamic QR code generation
- Adjustable attendance range

## URLs
- **Live Site**: [Will be updated after deployment]
- **GitHub**: [Will be updated after push]

## Demo Users

### Owner/Admin
- Mobile: 6201530654
- Password: Avinash

### Students (Demo Data)
- **Avinash Kumar**
  - Mobile: 6201530654
  - Password: AVIN0654
  - Seat: 1, Shift: 3 (2PM-6PM)
  - Custom Rate: ₹250/shift

- **Pooja Devi**
  - Mobile: 9876543210
  - Password: POOJ3210
  - Seat: 2, Shift: 1 (6AM-10AM)
  - Fixed Payment: ₹200 total

- **Ravi Sharma**
  - Mobile: 9988776655
  - Password: RAVI6655
  - Seat: 5, Shift: 4 (6PM-10PM)
  - Default Rate: ₹300/shift

- **Sunita Verma**
  - Mobile: 9988776644
  - Password: SUNI6644

*Plus 28 additional randomly generated students for testing*

## Data Architecture
- **Storage**: LocalStorage (Browser-based)
- **Student Records**: Full profile data with mobile-based indexing
- **WOW Records**: Seat allocations with custom payment settings
- **Payment Records**: Year/Month tracking with partial payment support
- **Attendance Records**: Date-wise GPS + QR verified check-ins

## Technology Stack
- Pure HTML/CSS/JavaScript (Vanilla JS)
- No frameworks or dependencies
- Font Awesome Icons (CDN)
- Google Fonts (Montserrat)
- Responsive design (PC + Mobile)

## Deployment
- **Platform**: Cloudflare Pages
- **Type**: Static HTML deployment
- **Status**: ✅ Active
- **Last Updated**: 2025-10-17

## User Guide

### For Students
1. Login with your mobile number and password
2. View your assigned seat and shift
3. Mark attendance (requires GPS + QR code)
4. View attendance history
5. Check due payments

### For Admin/Owner
1. Login with owner credentials
2. Manage students (Add/Edit/Remove)
3. Allocate seats via Graph or WOW view
4. Track payments (P Details/Pay Details)
5. View attendance logs
6. Setup GPS location and QR code

## Features in Detail

### Payment Marking Logic
- Green ✓: Full payment received
- Yellow ✓: Partial payment (shows remaining amount)
- Empty: No payment recorded
- Double-click on P Details to mark/modify payments

### Attendance Tracking
- GPS verification within 20m radius
- QR code scan required
- Tracks multiple IN/OUT times per day
- Monthly absent count displayed

### Seat Booking
- Double-click on shift to book
- Enter 10-digit mobile number
- Cancel booking with confirmation
- Conflicts prevented automatically

## Notes
- All data is stored in browser localStorage
- Print-friendly layout for all tables
- Responsive design works on all screen sizes
- Mobile location and camera permissions required for attendance
- Admin password required for critical operations

## Browser Support
- Chrome/Edge (Recommended)
- Firefox
- Safari
- Mobile browsers (iOS/Android)

## Security Features
- Admin password protection for sensitive actions
- Student data validation
- Duplicate mobile number prevention
- Attendance geo-fencing
- QR code verification

---

**Version**: 1.0  
**Author**: Library Work Automate Team  
**Contact**: [Your contact information]
