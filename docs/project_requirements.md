# ScamShield AI — Project Requirements

**Project Name:** ScamShield AI  
**Project Type:** AI-Powered Digital Scam Detection and Threat Intelligence Platform  
**Version:** 1.0  
**Status:** Initial Planning

---

## 1. Problem Statement

Digital scams and online fraud are increasing. Many people receive fraudulent SMS messages, suspicious links, fake job offers, lottery messages, fake payment requests, and messages pretending to come from trusted companies or banks.

People who are not familiar with cybersecurity may find it difficult to distinguish genuine messages from fraudulent ones.

For example:
- A fake bank message asking users to update their KYC details.
- A suspicious link claiming that a bank account will be blocked.
- A fake job offer asking candidates to pay a registration fee.
- A fraudulent prize message asking users to claim a reward.
- A fake company website pretending to be Amazon, Flipkart, or another trusted brand.

**Proposed Solution:**

ScamShield AI will be an AI-powered web application that analyses suspicious messages, URLs, and other digital content to identify potential scams.

It will use Machine Learning, Natural Language Processing (NLP), URL analysis, and threat intelligence to identify suspicious patterns, explain possible risks, and recommend safe actions.

The main objective is to help people make safer decisions before clicking links, sharing personal information, or transferring money.

## 2. Target Users

The application will be designed for:

1. General internet and smartphone users.
2. Students and job seekers receiving fake job offers.
3. Elderly people who may be targeted by digital fraud.
4. People who receive suspicious banking or payment messages.
5. Families who want to improve their digital safety.
6. Organisations interested in understanding digital scam trends.

## 3. Types of Scams to Detect

The initial system will focus on the following categories:

| Category | Example |
|---|---|
| Banking scams | Fake KYC updates and account-blocking messages |
| OTP scams | Messages asking users to share OTPs |
| Phishing | Fraudulent links designed to steal credentials |
| Fake job offers | Job messages demanding registration fees |
| Lottery and prize scams | Fake winning and reward notifications |
| Payment scams | Fake refund, UPI, and payment requests |
| Brand impersonation | Fake messages or websites pretending to be trusted companies |
| Investment scams | Messages promising unrealistic returns |
| Gaming scams | Fake rewards, gaming offers, and third-party links |

These categories are initial targets. Detection accuracy will be evaluated and improved using labelled datasets and real-world examples.

## 4. User Inputs

Users should be able to submit:

### Phase 1 — Initial Features
- SMS or suspicious text messages.
- Website URLs and shortened links.

### Phase 2 — Advanced Features
- Screenshots of suspicious messages.
- Images containing suspicious links or offers.
- Scam reports submitted by community members.

The system must validate submitted content and avoid opening suspicious links automatically.

## 5. AI System Outputs

After analysing submitted content, ScamShield AI should return:

1. **Risk Level:** Low, Medium, High, or Critical.
2. **Prediction:** Likely Safe, Suspicious, or Likely Scam.
3. **Risk Score:** A model-based score or clearly defined risk indicator.
4. **Scam Category:** Phishing, fake job, banking fraud, lottery scam, etc.
5. **Suspicious Indicators:** Specific reasons why the content may be dangerous.
6. **Recommended Action:** What the user should do next.
7. **Analysis Details:** Separate machine-learning predictions from rule-based and threat-intelligence findings.

The system must communicate uncertainty. A message classified as low risk must not be presented as guaranteed safe.

## 6. Functional Requirements

The application should provide the following features:

### FR-01: User Registration
Users can create an account using their name, email address, and password.

### FR-02: User Login
Registered users can log in securely and access their personal dashboard.

### FR-03: SMS Scanner
Users can submit SMS messages or suspicious text for AI analysis.

### FR-04: URL Scanner
Users can submit website links to check for phishing indicators and suspicious domains.

### FR-05: Scam Explanation
The system explains the indicators behind its prediction in understandable language.

### FR-06: Scan History
Users can view their previous scans, including dates, results, and risk levels.

### FR-07: Personal Security Dashboard
Users can view statistics such as:
- Total scans performed.
- High-risk scans detected.
- Medium-risk scans detected.
- Low-risk scans detected.
- Recent scan activity.

### FR-08: Scam Reporting
Users can report suspicious messages, links, or fraud attempts.

### FR-09: Community Threat Information
Users can view community reports that have been reviewed and verified by authorised moderators.

### FR-10: User Profile
Users can manage their account and privacy preferences.

## 7. Information Stored in the Database

The application may store:

### User Information
- User ID.
- Name.
- Email address.
- Account creation date.
- User preferences.

### Scan Information
- Scan ID.
- User ID.
- Scan type.
- Scan date and time.
- AI prediction.
- Risk level.
- Scam category.
- Explanation.
- Model version.

### Community Reports
- Report ID.
- Report category.
- Claimed company or brand.
- Suspicious URL, where applicable.
- Report description.
- Review status.
- Submission date.

**Privacy decision:** Raw SMS content and screenshots should not be stored by default. Users must explicitly opt in before their submitted content is retained. Sensitive information should be redacted wherever possible.

## 8. Privacy and Security Requirements

ScamShield AI must protect users' personal information.

1. Passwords must be securely managed by the authentication provider. The application must never store plain-text passwords.
2. Users must only be able to access their own private scan history.
3. Email addresses and personal information must not be publicly exposed.
4. OTPs, bank account numbers, phone numbers, and other sensitive information should be redacted where possible.
5. Raw messages and screenshots should not be retained without user consent.
6. Database access must be protected using authentication and appropriate access policies.
7. API keys and secret credentials must never be exposed in frontend code or public repositories.
8. Users should have the ability to delete their stored scan history and request account deletion.
9. Community reports must be moderated before being displayed as verified information.

## 9. Non-Functional Requirements

The application should aim to provide:

- **Usability:** Simple interface understandable to non-technical users.
- **Performance:** Return scan results within a reasonable time.
- **Reliability:** Handle invalid input and server errors gracefully.
- **Security:** Protect accounts, APIs, and stored information.
- **Scalability:** Allow future support for more users and scam categories.
- **Maintainability:** Use modular frontend, backend, and ML components.
- **Accessibility:** Responsive design and clear explanations.

## 10. Proposed Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python, JavaScript |
| Frontend | React + Vite |
| Styling | Tailwind CSS |
| Backend | FastAPI |
| Database | Supabase PostgreSQL |
| Authentication | Supabase Auth |
| Machine Learning | Scikit-learn |
| NLP | TF-IDF |
| URL Analysis | Python, tldextract |
| Screenshot OCR | Tesseract, OpenCV |
| API Testing | Postman |
| Version Control | Git + GitHub |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |

## 11. Development Phases

**Phase 1 — Core Application**
- Registration and login.
- SMS scanning.
- URL scanning.
- Scam explanation.
- Scan history.
- Personal dashboard.

**Phase 2 — Threat Intelligence**
- Community scam reporting.
- Verified threat information.
- Brand impersonation detection.
- Improved URL analysis.

**Phase 3 — Advanced AI Features**
- Screenshot analysis using OCR.
- Hindi and Odia language support.
- Improved ML models.
- Advanced threat pattern detection.

**Phase 4 — Future Expansion**
- Family protection features.
- Browser extension.
- Organisation security dashboard.
- Real-time threat alerts.

## 12. Project Success Criteria

The initial version will be considered successful when:

1. A user can register and log in securely.
2. A user can submit an SMS and receive an AI analysis.
3. A user can submit a URL and receive a risk assessment.
4. The system explains suspicious indicators.
5. Users can view their own scan history.
6. Users can see personal security statistics.
7. Users can submit scam reports.
8. Users can access moderated, verified community threat information.
9. User data is protected from unauthorised access.
10. The application is tested and deployed with working frontend, backend, database, and ML integration.

---

**End of Initial Project Requirements — Version 1.0**