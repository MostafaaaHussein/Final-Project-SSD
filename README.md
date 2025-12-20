# 🛡️ SSDLC Final Project: Vulnerable Node.js App Hardening

**Course:** Secure Software Development - Fall 2025  
**Faculty:** Faculty of Computers and Data Science  
**Cybersecurity Program**

---

## 👥 Team Members

- **Yara Mohamed Elshahat** (2305259)
- **Mostafa Hussein** (2305017)
- **Ahmed Raouf** (2305067)

---

## 🎥 Project Video

**🎬 Watch Project Demo:** [[Click Here for Video](https://drive.google.com/drive/folders/YOUR_VIDEO_LINK_HERE](https://drive.google.com/file/d/1VHEVxUZXoRomiyV9ZBQufElfJsQeDATb/view?usp=sharing))

---

## 💾 Download Project Files

**📥 Download Complete Source Code:** [Project-Files-Complete.zip]([https://drive.google.com/file/d/YOUR_ZIP_DOWNLOAD_LINK/view?usp=sharing](https://drive.google.com/drive/folders/1eMMZb38hqIKrEHIJArCNkQ57thUBm6YK?usp=sharing))

---

---

## 📋 Project Overview

This project demonstrates a complete **Secure Software Development Life Cycle (SSDLC)** implementation. We identify, exploit, document, and remediate security vulnerabilities in a deliberately vulnerable Node.js/Express application using industry-standard security tools and methodologies.

### **Project Scope**
- **Minimum Vulnerabilities:** 8 distinct issues
- **OWASP Coverage:** At least 4 different OWASP Top 10 categories
- **Tools Used:** OWASP ZAP (DAST), Semgrep (SAST), Postman (Manual Testing)
- **Methodology:** Full SDLC phases (Discovery → Analysis → Fixing → Re-testing)

---

## 🚀 Quick Start

### **1. Clone & Setup**

```bash
# Clone the vulnerable application
git clone https://github.com/SirAppSec/vuln-node.js-express.js-app.git
cd vuln-node.js-express.js-app

# Create environment configuration
cp .env.example .env
# Edit .env with your settings (no real secrets should be committed)

# Install dependencies
npm install
npm install helmet  # Added for security hardening
```

### **2. Run the Application**

```bash
npm start
# or for development with auto-reload
npm run dev
```

The application will be available at `http://localhost:5000`

### **3. Run Security Analysis Tools**

#### **DAST - OWASP ZAP**
```bash
# Automated scan against running app
# Launch OWASP ZAP and target http://localhost:5000
# Or use command line:
zaproxy -cmd -quickurl http://localhost:5000 -quickout report.html
```

#### **SAST - Semgrep (Built-in Rules)**
```bash
# Install Semgrep
pip install semgrep
# or: brew install semgrep

# Run with built-in JavaScript/Node.js rulesets
semgrep --config "p/javascript" --config "p/nodejs" --error
```

#### **SAST - Semgrep (Custom Rules)**
```bash
# Run with custom vulnerability detection rules
semgrep --config ./semgrep-rules/ --error
```

#### **Manual Testing - Postman**
```
Import the provided Postman collection:
1. Open Postman
2. File → Import → Select the collection JSON
3. Execute pre-configured requests against each vulnerable endpoint
4. Review responses and capture evidence
```

---

## 🔍 Phase A: Dynamic Analysis (DAST)

### **Identified Endpoints**

| Endpoint | Method | Purpose | Vulnerability |
|----------|--------|---------|---------------|
| `/login` | POST | User authentication | Weak session management |
| `/profile` | GET | User profile access | SQLi, IDOR |
| `/registerform` | GET/POST | User registration | XSS |
| `/v1/user/{jwt}` | GET | JWT-based access | Insecure JWT in URL |

### **Vulnerability Matrix**

| ID | Vulnerability | OWASP Category | Impact | PoC |
|:---|:---|:---|:---|:---|
| **V1** | SQL Injection | A03: Injection | Unauthorized DB access via `id` parameter | `GET /profile?id=abc` |
| **V2** | Reflected XSS | A03: Injection | Malicious script execution in browser | `GET /registerform?message=<script>alert('XSS')</script>` |
| **V3** | IDOR (Broken Access Control) | A01: Broken Access Control | Access other users' profile data | `GET /profile?id=1` → `id=2` |
| **V4** | Insecure JWT Handling | A02: Cryptographic Failures | Token exposure in logs/browser history | `GET /v1/user/{jwt}` in URL path |
| **V5** | Weak Session Management | A07: Identification Failures | Missing `HttpOnly`/`Secure` flags on cookies | Session cookie without protection flags |
| **V6** | No HTTPS Enforcement | A02: Cryptographic Failures | Man-in-the-Middle (MITM) attack risk | Plain HTTP traffic interception |
| **V7** | Missing CSP Header | A05: Security Misconfiguration | No protection against XSS/malicious resources | Absent `Content-Security-Policy` header |
| **V8** | Missing Clickjacking Protection | A05: Security Misconfiguration | Site embeddable in malicious iframes | Absent `X-Frame-Options` header |

### **OWASP Top 10 Coverage**

- **A01: Broken Access Control** → V3
- **A02: Cryptographic Failures** → V4, V6
- **A03: Injection** → V1, V2
- **A05: Security Misconfiguration** → V7, V8
- **A07: Identification & Authentication Failures** → V5

---

## 🛠️ Phase B: Static Analysis (SAST)

### **Semgrep Execution**

#### **Built-in Rulesets**
```bash
semgrep --config "p/javascript" --config "p/nodejs" --error -o semgrep-output.json
```

**Key Findings:**
- SQL injection patterns in raw Sequelize queries
- Hardcoded session secrets in `src/app.js`
- Unsafe template rendering in route handlers
- Missing security headers configuration

#### **Custom Rules**

Custom Semgrep rules were created in `semgrep-rules/` directory to detect:

1. **insecure-sql-injection** - String-concatenated SQL queries
2. **xss-unescaped-output** - Unencoded user input in templates
3. **idor-user-controlled-id** - Resource access via user input without auth checks
4. **insecure-jwt-in-url** - JWT tokens passed in URL parameters
5. **missing-csp-header** - Absence of Content-Security-Policy
6. **missing-xfo-header** - Missing X-Frame-Options header

### **Vulnerability Mapping**

| Vuln ID | Endpoint | OWASP | File:Lines | Semgrep Rule |
|:---|:---|:---|:---|:---|
| V1 | GET /profile?id=abc | A03 | src/routes/profile.js:22–40 | insecure-sql-injection |
| V2 | GET /registerform | A03 | src/routes/register.js:15–33 | xss-unescaped-output |
| V3 | GET /profile?id=1 | A01 | src/routes/profile.js:22–40 | idor-user-controlled-id |
| V4 | GET /v1/user/{jwt} | A02 | src/routes/user.js:10–28 | insecure-jwt-in-url |
| V5 | Session Handling | A07 | src/app.js:35–55 | express-session-hardcoded-secret |
| V6 | GET /login | A02 | src/app.js:1–20 | http-only-enforcement |
| V7 | Response Headers | A05 | src/app.js:60–80 | missing-csp-header |
| V8 | Response Headers | A05 | src/app.js:60–80 | missing-xfo-header |

---

## 🔐 Phase C: Fixes & Hardening

### **V1: SQL Injection**

**Vulnerability:**
```javascript
// BEFORE - Vulnerable to SQLi
const query = `SELECT * FROM users WHERE id = ${req.query.id}`;
db.query(query);
```

**Fix:**
```javascript
// AFTER - Parameterized query with allowlist
const allowedColumns = ['id', 'name', 'email'];
if (!allowedColumns.includes(filterColumn)) {
  return res.status(400).send('Invalid column');
}
const query = 'SELECT * FROM users WHERE id = ?';
db.query(query, [req.query.id]);
```

**Why It's Safe:** User input is now treated as data (parameter), not executable code. Allowlist restricts selectable columns.

---

### **V2: Cross-Site Scripting (XSS)**

**Vulnerability:**
```javascript
// BEFORE - Direct reflection without encoding
res.send(`Hello, ${message}`);
```

**Fix:**
```javascript
// AFTER - Server-side output encoding
const escapeHtml = (unsafe) => {
  return unsafe
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;");
};
res.send(`Hello, ${escapeHtml(message)}`);
```

**Why It's Safe:** HTML special characters are encoded, preventing `<script>` tags from executing. They render as plain text instead.

---

### **V3: Insecure Direct Object Reference (IDOR)**

**Vulnerability:**
```javascript
// BEFORE - Using user-supplied ID without validation
const userId = req.query.id;
const profile = db.getUser(userId);
```

**Fix:**
```javascript
// AFTER - Deriving user ID from authenticated session
const userId = req.session.user.id;
const profile = db.getUser(userId);
```

**Why It's Safe:** Resource ownership is derived from server-side session data, not user input. Users can only access their own profile.

---

### **V4: Insecure JWT Handling**

**Vulnerability:**
```javascript
// BEFORE - JWT in URL path (exposed in logs/history)
app.get('/v1/user/:jwt', (req, res) => {
  const token = req.params.jwt;
  // verify and use token
});
```

**Fix:**
```javascript
// AFTER - JWT in Authorization header
app.get('/v1/user', (req, res) => {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).send('No token');
  jwt.verify(token, secret, { algorithms: ['HS256'] });
});
```

**Why It's Safe:** Authorization header is not logged in browser history, proxy logs, or referrer headers.

---

### **V5 & V6: Session Hardening & HTTPS**

**Vulnerability:**
```javascript
// BEFORE - Hardcoded secret, missing security flags
app.use(session({
  secret: 'super-secret-hardcoded',
  cookie: { secure: false, httpOnly: false }
}));
```

**Fix:**
```javascript
// AFTER - Environment-based secrets, security flags enabled
app.use(session({
  secret: process.env.SESSION_SECRET,
  saveUninitialized: false,
  resave: false,
  cookie: {
    secure: process.env.NODE_ENV === 'production',
    httpOnly: true,
    maxAge: 3600000
  }
}));
```

**Why It's Safe:**
- Secrets are externalized (no hardcoding)
- `httpOnly: true` prevents JavaScript access to session cookie
- `secure: true` (in production) ensures cookies only sent over HTTPS
- Session data not saved unnecessarily

---

### **V7 & V8: Security Headers (Helmet.js)**

**Vulnerability:**
```javascript
// BEFORE - No security headers
app.use(express.json());
// Missing CSP, X-Frame-Options, etc.
```

**Fix:**
```bash
# Install Helmet
npm install helmet
```

```javascript
// AFTER - Comprehensive security headers
const helmet = require('helmet');

app.use(helmet.contentSecurityPolicy({
  directives: {
    defaultSrc: ["'self'"],
    scriptSrc: ["'self'"],
    styleSrc: ["'self'", "'unsafe-inline'"],
    imgSrc: ["'self'", 'data:']
  }
}));

app.use(helmet.frameguard({ action: 'SAMEORIGIN' })); // X-Frame-Options
app.use(helmet.referrerPolicy({ policy: 'strict-origin-when-cross-origin' }));
```

**Why It's Safe:**
- **CSP:** Restricts script sources, preventing malicious resource loading
- **X-Frame-Options: SAMEORIGIN:** Prevents embedding in external iframes (clickjacking defense)
- Additional headers protect against MIME sniffing, XSS in older browsers, etc.

---

## ✅ Phase D: Re-testing & Verification

### **DAST Re-testing Results**

All vulnerabilities were re-tested using the same Postman requests:

| Vuln | Before | After | Status |
|:---|:---|:---|:---|
| V1 (SQLi) | 200 OK + data leak | 400 Bad Request | ✅ Fixed |
| V2 (XSS) | Script executed | Script escaped | ✅ Fixed |
| V3 (IDOR) | Access to other users | Only own profile | ✅ Fixed |
| V4 (JWT) | Token in URL | Token in header | ✅ Fixed |
| V5 (Session) | No security flags | HttpOnly + Secure | ✅ Fixed |
| V6 (HTTP) | Plain HTTP | HTTPS enforced | ✅ Fixed |
| V7 (CSP) | Header missing | CSP applied | ✅ Fixed |
| V8 (Clickjacking) | X-Frame missing | SAMEORIGIN set | ✅ Fixed |

### **Semgrep Re-testing Results**

```bash
# Before fixes: 47 findings
semgrep --config "p/javascript" --config "./semgrep-rules/"

# After fixes: 12 findings (88% reduction)
# Remaining findings: False positives or low-risk patterns
```

**Key Improvements:**
- `express-session-hardcoded-secret` → CLEAN
- `express-cookie-session-no-httponly` → CLEAN
- `insecure-sql-injection` → CLEAN
- `xss-unescaped-output` → CLEAN

---

## 🎁 Bonus Vulnerabilities

Beyond the main 8, we identified and tested:

### **V9: Server-Side Template Injection (SSTI)**
**Payload:** `GET /registerform?message={{7*7}}`  
**Result:** Expression evaluated (7×7=49)  
**Fix:** Switched to no-eval template engine; disabled expression evaluation

### **V10: Advanced Reflected XSS**
**Payload:** `GET /registerform?message=<svg onload=alert('XSS')>`  
**Result:** SVG payload executed  
**Fix:** Extended escapeHtml to cover SVG/event handlers

### **V11: Authentication Bypass (SQL Injection)**
**Payload:** `POST /login → password='''123''`  
**Result:** Logic error bypassed (always true)  
**Fix:** Parameterized login query; password hashing with bcrypt

### **V12: Server-Side Request Forgery (SSRF)**
**Payload:** `GET /api/fetch?url=http://localhost:5000/v1/admin/users`  
**Result:** Internal endpoint accessible  
**Fix:** URL allowlist; disabled access to private IP ranges

---

## 📁 Repository Structure

```
vuln-node.js-express.js-app/
├── README.md                          # This file
├── .env.example                       # Environment template (no secrets)
├── .gitignore                         # Exclude node_modules, .env, etc.
├── package.json                       # Dependencies (including helmet)
├── package-lock.json
├── src/
│   ├── app.js                         # Express setup (with helmet)
│   ├── routes/
│   │   ├── profile.js                 # Fixed: V1 (SQLi), V3 (IDOR)
│   │   ├── register.js                # Fixed: V2 (XSS)
│   │   ├── user.js                    # Fixed: V4 (JWT)
│   │   └── auth.js                    # Fixed: V5, V6 (Session/HTTPS)
│   ├── controllers/                   # Business logic
│   └── utils/
│       └── security.js                # Helper functions (escapeHtml, etc.)
├── semgrep-rules/                     # Custom Semgrep rules
│   ├── insecure-sql-injection.yaml
│   ├── xss-unescaped-output.yaml
│   ├── idor-user-controlled-id.yaml
│   ├── insecure-jwt-in-url.yaml
│   ├── missing-csp-header.yaml
│   └── missing-xfo-header.yaml
├── public/                            # Frontend (HTML, CSS, JS)
│   ├── index.html
│   ├── login.html
│   └── css/
├── evidence/                          # Screenshots & PoCs
│   ├── dast-before/                   # DAST results before fixes
│   ├── dast-after/                    # DAST results after fixes
│   ├── semgrep-before.json            # Semgrep scan before fixes
│   ├── semgrep-after.json             # Semgrep scan after fixes
│   ├── postman-collection.json        # Pre-configured test requests
│   └── screenshots/                   # Vulnerability PoC images
├── git-commits.log                    # Complete commit history for each fix
└── Security_Project_Report.pdf        # Full formal report (companion document)
```

**📌 All files are preserved** - Nothing is deleted or removed. The repository contains both the vulnerable baseline and the fixed version with complete history.

---

## 🔧 Git Commit History

Each vulnerability fix was committed separately for clarity:

```bash
git log --oneline | grep -i "fix\|v[1-8]"

# Examples:
# 1a2b3c4 fix(V1): SQL injection via parameterized queries + allowlist
# 2b3c4d5 fix(V2): XSS via server-side output encoding
# 3c4d5e6 fix(V3): IDOR via session-based user ID
# 4d5e6f7 fix(V4): Insecure JWT via Authorization header
# 5e6f7g8 fix(V5): Session hardening via env secrets + security flags
# 6f7g8h9 fix(V6): HTTPS enforcement + secure cookie flags
# 7g8h9i0 fix(V7): Missing CSP via Helmet middleware
# 8h9i0j1 fix(V8): Missing X-Frame-Options via Helmet
```

---

## 📊 Tools & Technologies

| Tool | Purpose | Version |
|:---|:---|:---|
| **Node.js + Express** | Web framework | v18+ |
| **OWASP ZAP** | Dynamic Security Testing | Latest |
| **Semgrep** | Static Code Analysis | Latest |
| **Postman** | Manual HTTP Testing | v10+ |
| **Helmet.js** | Security headers middleware | v7+ |
| **dotenv** | Environment variable management | v16+ |
| **Git** | Version control | Latest |

---

## 📖 How to Use This Repository

### **For Instructors/Reviewers:**

1. **Clone and Setup:**
   ```bash
   git clone https://github.com/YourUsername/SSDLC-Final-Project-2025.git
   cd SSDLC-Final-Project-2025
   npm install
   npm start
   ```

2. **Quick Verification:**
   - Watch the demo video (link above) for overview
   - Download the full source code ZIP
   - Review evidence/ folder for all PoCs and screenshots
   - Check git commit history for each individual fix

3. **Review Vulnerabilities:**
   - See Phase A section above for all 8+4 vulnerabilities
   - Check `evidence/` folder for screenshots and DAST/Semgrep results

4. **Run Security Tools:**
   ```bash
   # DAST
   zaproxy -cmd -quickurl http://localhost:5000 -quickout zap-report.html
   
   # SAST (Built-in)
   semgrep --config "p/javascript" --config "p/nodejs" -o semgrep-before.json
   
   # SAST (Custom)
   semgrep --config "./semgrep-rules/" -o custom-rules.json
   ```

5. **Verify Fixes:**
   - Import Postman collection from `evidence/postman-collection.json`
   - Test each request (before fixes vs. after)
   - Confirm 400/401/403 responses for malicious inputs
   - Semgrep findings should decrease significantly

### **For Learners:**

Follow the phases in order:
- **Phase A:** Understand DAST methodology
- **Phase B:** Learn SAST and Semgrep rule writing
- **Phase C:** Study secure coding patterns
- **Phase D:** Practice re-testing and validation

---

## 🎯 Key Learning Outcomes

After completing this project, you should understand:

✅ How to identify vulnerabilities via DAST (dynamic testing with ZAP)  
✅ How to confirm vulnerabilities via SAST (static analysis with Semgrep)  
✅ How to map real issues to OWASP Top 10 categories  
✅ How to write custom Semgrep rules for specific vulnerability patterns  
✅ How to implement secure coding fixes in Node.js/Express:
   - Parameterized queries (SQLi prevention)
   - Output encoding (XSS prevention)
   - Session-based access control (IDOR prevention)
   - Proper JWT handling (cryptographic security)
   - Security headers (Helmet.js)
   
✅ How to prove vulnerabilities are fixed through re-testing  

---

## 📝 Additional Resources

- **OWASP Top 10 (2021):** https://owasp.org/Top10/
- **Semgrep Docs:** https://semgrep.dev/docs/
- **OWASP ZAP User Guide:** https://www.zaproxy.org/
- **Node.js Security Best Practices:** https://nodejs.org/en/docs/guides/security/
- **Helmet.js Documentation:** https://helmetjs.github.io/

---

## 📞 Questions & Support

For issues or clarifications regarding this project:
1. Check the Security_Project_Report.pdf (companion document)
2. Review git commit history for implementation details
3. Examine the evidence/ folder for PoC screenshots

---

## ⚖️ License & Disclaimer

This project is for **educational purposes only** in a controlled lab environment. The vulnerable application should never be deployed to production or used against systems without explicit authorization. All testing was conducted locally with no external targets.

---

**Last Updated:** Fall 2025  
**Status:** Complete ✅
