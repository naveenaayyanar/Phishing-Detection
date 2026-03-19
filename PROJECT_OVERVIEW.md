# Phishing Website Detection System - Project Overview

## 🎯 Project Description
A modern, beginner-friendly web application for detecting phishing websites using rule-based URL analysis. Designed as a final-year project for Cyber Forensic Science students.

## 🎨 Design Style
- **Color Palette**: Blue (#2563EB), Dark Navy, White, with Slate grays
- **Threat Indicators**: Green (Safe), Yellow (Suspicious), Red (Phishing)
- **UI Style**: Clean, professional, cybersecurity-themed with modern cards, soft shadows, and rounded corners

## 📋 Features Implemented

### 1. **Header Component**
- Sticky navigation bar with branding
- "Live Demo" badge
- Navigation links (Home, About, Documentation)

### 2. **Landing Page**
- Large, centered URL input field
- "Check URL" button with loading state
- Example URL buttons (Safe, Suspicious, Phishing)
- Information badges (Rule-based analysis, No ML)

### 3. **Loading Animation**
- Professional loading screen during analysis
- Step-by-step progress indicators
- Shield icon with spinner animation

### 4. **Result Card**
- Color-coded verdict (SAFE/SUSPICIOUS/PHISHING)
- Risk score with progress bar (0-100)
- Clear alert messages with icons
- Analyzed URL display

### 5. **Rule Analysis Section**
Displays 7 rule-based security checks:
- ✅ URL Length Analysis (>75 characters)
- ✅ IP Address Usage Detection
- ✅ @ Symbol Detection (URL obfuscation)
- ✅ Subdomain Count Analysis (>3 subdomains)
- ✅ Suspicious Keywords Scanner
- ✅ HTTPS Availability Check
- ✅ URL Shortener Detection

Each rule shows:
- Triggered/Not Triggered status
- Color-coded severity (High/Medium/Low)
- Detailed explanation

### 6. **Statistics Summary**
Four key metrics displayed in cards:
- Total Scans
- Safe URLs
- Threats Detected
- Average Risk Score

### 7. **Forensic Log**
- Table format with columns: Date & Time, URL, Result, Risk Score
- Pre-loaded sample data for demonstration
- Color-coded badges for threat levels
- Supports last 10 scans
- Professional empty state

### 8. **Action Buttons**
- "New Analysis" - Clear results and start fresh
- "Export Report" - Print/save functionality

### 9. **How It Works Section**
- 4-step process explanation
- Visual icons for each step
- Educational information box explaining rule-based approach

### 10. **Footer**
- Project branding
- "Final Year Project – Cyber Forensic Science" label
- Year indicator (2026)

## 🔧 Technical Implementation

### Architecture
- **Frontend**: React 18 with TypeScript
- **Styling**: Tailwind CSS v4
- **Icons**: Lucide React
- **UI Components**: Radix UI primitives
- **State Management**: React Hooks (useState, useRef)

### Key Components
```
/src/app/
├── App.tsx                          # Main application orchestrator
├── components/
│   ├── header.tsx                   # Sticky header with branding
│   ├── landing-page.tsx             # URL input and hero section
│   ├── loading-analysis.tsx         # Loading animation
│   ├── result-card.tsx              # Threat level verdict display
│   ├── rule-analysis.tsx            # Individual rule results
│   ├── stats-summary.tsx            # Statistics cards
│   ├── forensic-log.tsx             # Analysis history table
│   ├── action-buttons.tsx           # New analysis & export
│   ├── how-it-works.tsx             # Educational section
│   └── footer.tsx                   # Project footer
└── utils/
    └── url-analyzer.ts              # Rule-based analysis logic
```

### Analysis Algorithm
```typescript
Risk Score Calculation:
- @ Symbol: +30 points (High severity)
- IP Address: +25 points (High severity)
- No HTTPS: +20 points (Medium severity)
- Subdomain >3: +15 points (Medium severity)
- URL Shortener: +12 points (Low severity)
- URL >75 chars: +10 points (Low severity)
- Keywords: +8 per keyword (Medium severity)

Threat Levels:
- 0-30: SAFE (Green)
- 31-60: SUSPICIOUS (Yellow)
- 61+: PHISHING (Red)
```

## 🎓 Educational Value

### For Presentations
- Clear visual hierarchy
- Easy to explain rules
- Professional appearance
- Live demonstration ready
- No complex setup required

### For Viva/Defense
- Transparent decision-making (no black box)
- Each rule is explainable
- Forensic log demonstrates audit trail
- Statistics show system effectiveness

## 🚀 Usage Instructions

### Testing URLs
**Safe Examples:**
- https://www.google.com
- https://www.github.com

**Suspicious Examples:**
- http://login-verify-account-secure.com
- http://bit.ly/secure-login

**Phishing Examples:**
- http://192.168.1.1@paypal-secure.com
- http://verify-account-suspended-unusual-activity-confirm-now.com

### Features to Demonstrate
1. Enter a URL and click "Check URL"
2. Watch the professional loading animation
3. Review the color-coded verdict
4. Examine each rule and its status
5. Check statistics summary
6. View forensic log with analysis history
7. Click "New Analysis" to test another URL

## 📊 System Capabilities

### Strengths
- ✅ Fast, real-time analysis
- ✅ No training data required
- ✅ Fully transparent results
- ✅ Educational and demonstrative
- ✅ Professional UI/UX
- ✅ Forensic audit trail
- ✅ Beginner-friendly interface

### Limitations (by Design)
- Rule-based (not ML-based)
- Client-side only (no backend)
- Educational demonstration tool
- Limited to 7 predefined rules

## 🎯 Target Audience
- College students studying cybersecurity
- Non-technical users learning about phishing
- Educators demonstrating security concepts
- Final-year project presentations

## 🏆 Presentation Tips
1. Start with the "How It Works" section
2. Use example URLs to demonstrate each threat level
3. Explain each rule individually
4. Show the forensic log for investigation capability
5. Emphasize transparency and educational value
6. Highlight the professional UI design

## 📝 License & Academic Use
This is a demonstration/educational project designed for final-year academic presentations in Cyber Forensic Science programs.

---

**Built with modern web technologies for academic excellence** ✨
