# CrisisConnect - Disaster Coordination Platform

## 🚀 How to Run (Contest Demo)

### Simplest Method:
1. Open `index.html` in your web browser
2. Click "Get Started" or "Login"
3. Everything works!

### No setup needed!
- No server installation
- No database setup
- No npm or dependencies
- Just open HTML file

## Login Credentials (for testing)
- **Username:** admin
- **Password:** 123456
- (Any username/password works in demo)

## 📁 Folder Structure

CrisisConnect/
│
├── 📄 index.html                        ← HOME PAGE (START HERE)
├── 📄 README.md                         ← How to run
│
├── 📁 pages/                            ← All app pages
│   ├── login.html
│   ├── dashboard.html
│   ├── incidents.html
│   ├── missions.html
│   ├── resources.html
│   ├── shelter-logistics.html
│   ├── disaster-map.html
│   ├── analytics.html
│   └── user-management.html
│
├── 📁 assets/
│   │
│   ├── 📁 css/
│   │   ├── main.css                 ← Global styles
│   │   ├── dashboard.css            ← Dashboard styles
│   │   ├── responsive.css           ← Mobile styles
│   │   └── animations.css           ← Transitions
│   │
│   ├── 📁 js/
│   │   ├── main.js                  ← App initialization
│   │   ├── navigation.js            ← Page navigation
│   │   ├── auth.js                  ← Login/logout logic
│   │   │
│   │   ├── 📁 modules/              ← Feature logic
│   │   │   ├── incidents.js         ← Incident CRUD
│   │   │   ├── missions.js          ← Mission logic
│   │   │   ├── resources.js         ← Resource tracking
│   │   │   ├── shelters.js          ← Shelter management
│   │   │   ├── logistics.js         ← Supply distribution
│   │   │   ├── dashboard.js         ← KPI calculations
│   │   │   ├── map.js               ← Leaflet map logic
│   │   │   ├── analytics.js         ← Chart.js setup
│   │   │   └── reports.js           ← Report generation
│   │   │
│   │   ├── 📁 data/                 ← Mock data
│   │   │   ├── incidents.js         ← Mock incidents
│   │   │   ├── missions.js          ← Mock missions
│   │   │   ├── resources.js         ← Mock resources
│   │   │   ├── shelters.js          ← Mock shelters
│   │   │   ├── teams.js             ← Mock teams
│   │   │   ├── users.js             ← Mock users
│   │   │   └── storage.js           ← Storage utility
│   │   │
│   │   └── 📁 utils/                ← Helper functions
│   │       ├── validation.js        ← Form validation
│   │       ├── formatters.js        ← Data formatting
│   │       ├── notifications.js     ← SweetAlert2 helpers
│   │       └── helpers.js           ← General utilities
│   │
│   └── 📁 images/
│       ├── logo.png
│       ├── logo-icon.png
│       ├── favicon.ico
│       └── placeholder.png
│
└── 📁 vendor/                           ← CDN libraries (downloaded)
    ├── bootstrap.min.css
    ├── bootstrap.bundle.min.js
    ├── leaflet.min.css
    ├── leaflet.min.js
    ├── chart.min.js
    ├── sweetalert2.min.js
    ├── axios.min.js
    └── fontawesome.all.min.js

    ## ✨ Features Working
✅ Home page with navigation
✅ Login authentication
✅ Dashboard with KPIs
✅ Incident management
✅ Mission dispatch
✅ Resource tracking
✅ Disaster map
✅ Analytics
✅ Data persistence (localStorage)

## 🔧 Technologies Used
- HTML5
- CSS3
- JavaScript (ES6)
- Bootstrap 5
- Leaflet.js
- Chart.js
- SweetAlert2

## 📝 Notes
- All data is stored in browser (localStorage)
- No internet required after initial load
- Data persists on page refresh
- Works on desktop, tablet, mobile

## 🏆 For Judges
This is a frontend-only demo with mock backend for quick deployment. 
Perfect for demonstration purposes with zero dependencies!