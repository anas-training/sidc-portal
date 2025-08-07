# SIDC NGO Mental Health Analytics Portal

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Status](https://img.shields.io/badge/status-active-success.svg)

## 🚀 Overview

Advanced analytics portal for SIDC NGO's mental health therapy program. This system provides comprehensive therapist performance tracking, anomaly detection, and compliance monitoring for mental health services management.

## ✨ Features

### 📊 Core Analytics
- **Real-time Dashboard**: Executive overview with critical metrics
- **Individual Therapist Profiles**: Detailed performance analytics for 20+ therapists
- **Anomaly Detection**: Automatic identification of scheduling conflicts and overloads
- **Compliance Monitoring**: Track Sunday violations and policy adherence

### 🎯 Key Capabilities
- **Session Tracking**: Monitor session volumes, patterns, and distributions
- **Patient Diversity Analysis**: Track unique patient codes and retention rates
- **Workload Management**: Identify burnout risks and overload patterns
- **Specialization Tracking**: Monitor focus areas (LGBTQ+, Women's Health, Youth, etc.)
- **Time Conflict Detection**: Automatic double-booking identification
- **Key Population Analytics**: Track services to vulnerable populations

### 💻 Technical Features
- **Responsive Design**: Works on desktop, tablet, and mobile
- **Matrix Rain Animation**: Cyberpunk-inspired visual effects
- **Interactive Charts**: Dynamic data visualization
- **Search Functionality**: Quick therapist lookup
- **Monthly Data Management**: Upload and track data by month
- **Export Ready**: Data formatted for reporting

## 🛠️ Installation

### Quick Start (GitHub Pages)

1. Fork this repository
2. Go to Settings → Pages
3. Select "Deploy from branch" 
4. Choose "main" branch and "/ (root)" folder
5. Click Save
6. Your portal will be available at: `https://[your-username].github.io/sidc-portal/`

### Local Development

```bash
# Clone the repository
git clone https://github.com/[your-username]/sidc-portal.git

# Navigate to project directory
cd sidc-portal

# Open in browser (no server required - pure HTML/CSS/JS)
open index.html
# or
start index.html  # Windows
# or
xdg-open index.html  # Linux
```

## 📁 Project Structure

```
sidc-portal/
│
├── index.html          # Main portal application
├── README.md          # Documentation (this file)
├── LICENSE            # MIT License
└── data/              # Sample data files (optional)
    └── july-2025.csv  # Sample monthly data
```

## 📊 Data Format

### Monthly Upload Format (CSV)
```csv
Therapist,Code,Date,Time,SessionType,PatientCode,Category,Duration
Elie Ghadban,EG2025,2025-07-01,09:00,Center,ABC1234F,Women,45
Marina Abi Khalil,MA2025,2025-07-01,10:00,Online,DEF5678M,LGBTQ+,45
```

### Required Fields
- **Therapist**: Full name
- **Code**: Unique therapist identifier
- **Date**: YYYY-MM-DD format
- **Time**: HH:MM format (24-hour)
- **SessionType**: "Online" or "Center"
- **PatientCode**: Unique patient identifier
- **Category**: Population category
- **Duration**: Session length in minutes

## 🎨 Customization

### Modify Color Scheme
Edit the CSS variables in `index.html`:

```css
:root {
    --primary: #00ff88;      /* Main accent color */
    --secondary: #00aaff;    /* Secondary accent */
    --danger: #ff4757;       /* Alert/warning color */
    --warning: #ffd93d;      /* Caution indicators */
    --purple: #a855f7;       /* Special highlights */
}
```

### Add New Therapists
Add to the `therapistsData` object in the JavaScript section:

```javascript
"New Therapist Name": {
    code: "NT2025",
    sessions: 75,
    uniqueCodes: 25,
    // ... other metrics
}
```

## 📈 Key Metrics Tracked

### Performance Indicators
- **Total Sessions**: Monthly session count
- **Unique Patients**: Diversity of patient base
- **Working Days**: Active days per month
- **Max Daily Load**: Peak sessions in one day
- **Overload Days**: Days exceeding 6 sessions
- **Sunday Violations**: Work on rest days
- **Time Conflicts**: Double-booking incidents
- **Activity Level**: Percentage of available days worked

### Specialization Categories
- Women's Mental Health
- LGBTQ+ Support Services
- Youth & Adolescent Care
- High-Risk Populations
- Substance Use Support
- Assessment Services
- General Practice

## 🔒 Security & Privacy

- **No Backend Required**: All processing happens client-side
- **No Data Storage**: Data remains in browser memory only
- **HIPAA Considerations**: No patient names, only codes
- **Secure by Design**: No external API calls or data transmission

## 🚨 Critical Alerts System

The portal automatically flags:
- Sessions exceeding 10 per day (burnout risk)
- Sunday work violations
- Time conflicts and double bookings
- Activity below 20% (underutilization)
- Data entry errors
- Extended working hours (14+ hours)

## 📝 Usage Guide

### For Administrators
1. **Monthly Review**: Check executive dashboard for overview
2. **Individual Analysis**: Click therapist cards for detailed view
3. **Upload Data**: Use upload section for new month data
4. **Export Reports**: Use browser print for PDF reports

### For Supervisors
1. **Monitor Workload**: Check overload indicators
2. **Track Compliance**: Review Sunday violations
3. **Identify Patterns**: Use heatmap for activity visualization
4. **Support Planning**: Identify therapists needing support

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see below:

```
MIT License

Copyright (c) 2025 SIDC NGO

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 🆘 Support

For issues, questions, or suggestions:
1. Open an issue on GitHub
2. Contact SIDC NGO IT Department
3. Review documentation at `/docs` (if available)

## 🎯 Roadmap

### Version 1.1 (Planned)
- [ ] Export to Excel functionality
- [ ] Automated monthly reports
- [ ] Email notifications for critical alerts
- [ ] Multi-language support (Arabic/English)

### Version 1.2 (Future)
- [ ] API integration for automated data import
- [ ] Advanced predictive analytics
- [ ] Mobile app companion
- [ ] Team collaboration features

## 💡 Quick Tips

1. **Best viewed**: Chrome, Firefox, Safari (latest versions)
2. **Optimal resolution**: 1920x1080 or higher
3. **Data format**: UTF-8 encoded CSV files
4. **Performance**: Can handle up to 10,000 sessions per month

## 🏆 Credits

- **Development**: SIDC NGO Development Team
- **Design**: Mental Health Analytics Division
- **Data Structure**: Therapy Services Department
- **Testing**: Quality Assurance Team

---

**Built with ❤️ for mental health professionals**

*Making therapy services management smarter, faster, and more effective*