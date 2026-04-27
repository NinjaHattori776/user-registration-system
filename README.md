# 👤 User Registration & Profile System — UML Sequence Design

A **UML sequence diagram project** modelling the core authentication and profile flows of a web application — specifically the user registration flow and the view user profile flow. The diagrams cover interactions between the user, frontend pages, and the backend users database.

---

## 📋 Project Overview

Two sequence diagrams model the primary user-facing flows of an account-based web platform:

1. **Registration Flow** — New user signs up, with a forgotten password path
2. **View User Profile Flow** — Authenticated user navigates to their profile via menu options, with admin and student role differentiation

---

## 📊 Sequence Diagrams

### 1. Register (`sequence-register.svg`)

Models the full registration and login interaction:

| Participant | Role |
|-------------|------|
| `User` | End user attempting to register or log in |
| `Login and Registration Page` | Frontend authentication UI |
| `Registration Page` | Dedicated registration form |
| `Forget Password Page` | Password recovery flow |
| `Users Database` | Backend data store for user credentials |
| `User Profile` | Profile page after successful authentication |

**Flow:**
- User visits Login page → opts to Register → fills form → stored in database → redirected to profile
- Alternate path: User forgets password → recovery flow → database update → redirected to profile

---

### 2. View User Profile (`sequence-view-profile.svg`)

Models the profile navigation flow for authenticated users:

| Participant | Role |
|-------------|------|
| `Student` | Standard authenticated user |
| `Admin` | Administrator user with elevated access |
| `Menu` | Application navigation menu |
| `Menu Options` | Dropdown/sidebar options |
| `Option Page` | Selected content page |
| `Database` | Backend data store |

**Flow:**
- Logged-in user opens menu → selects option → system checks role (Student/Admin) → loads appropriate page from database

---

## 📁 Project Structure

```
user-registration-system/
├── README.md
├── .gitignore
└── docs/
    └── diagrams/
        ├── sequence-register.svg       # Registration sequence diagram (open in browser)
        ├── sequence-view-profile.svg   # View profile sequence diagram (open in browser)
        └── sequence-diagrams.vpp       # Visual Paradigm source file
```

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| [Visual Paradigm](https://www.visual-paradigm.com/) | UML sequence diagram design |
| UML 2.x | Industry-standard modelling language |
| SVG | Exported diagrams — viewable in any browser |

---

## 💡 Design Highlights

- **Role-based access** — Student and Admin paths diverge at the menu navigation level
- **Alternate flows** — Forget Password is modelled as a proper alternate path, not an afterthought
- **Database as participant** — backend storage is explicitly shown as a sequence participant, clarifying where data is read/written

---

## 👤 Author

**Hashir Tariq** — Software Engineering / System Design  
*Created: January 2023*

---

## 📄 License

MIT License — Open for educational and portfolio reference.
