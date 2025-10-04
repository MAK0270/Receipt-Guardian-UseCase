# Receipt-Guardian-UseCase
Use case documentation for Receipt Guardian - Family Financial Tracking &amp; Education App
# Receipt Guardian – Use Case Documentation

**Organization:**  
Country: United Arab Emirates (Al Ain)  
Primary Contact: Mariam Abdulwahab Alrayssi (H00412697@hct.ac.ae)  
_Logos to be added_

---

## 1. Use Case Summary Table

| Item | Details |
|------|----------|
| **Category** | Accessibility, Financial Technology (FinTech), Family & Youth Financial Education |
| **Problem Addressed** | Manual expense tracking is inefficient, prone to errors, and lacks family-wide visibility |
| **Key Aspects of Solution** | - Mobile app with OCR<br>- Budget tracking and alerts<br>- Role-based sharing (parents/children)<br>- Security (AES-256, MFA) |
| **Technology Keywords** | OCR, Android, Firebase, AES-256, Multi-Factor Authentication (MFA), GitHub Actions, AWS, CI/CD |
| **Data Availability** | Private (scanned receipts by users, no public datasets mentioned) |
| **Metadata (Type of Data)** | Visual (receipt images), Text (extracted receipt info), User input (budget, notes) |
| **Model Training & Fine-Tuning** | OCR logic (pre-trained models adapted), error correction using user input suggestions |
| **Testbeds / Pilot Deployments** | Internal UAT and beta testing with >10 users, Android Studio emulator, family use cases |
| **Code Repositories** | Managed with Android Studio |

---

## 2. Use Case Description

### 2.1 Context & Background
Managing personal finances and expenses is challenging, especially for families. Parents often struggle to monitor children’s spending, and manual receipt storage is outdated and time-consuming.

### Objectives
- Provide a modern, paperless solution for tracking expenses.  
- Allow parents to monitor children’s spending habits.  
- Automate data capture through OCR.  
- Offer secure, accessible, and user-friendly budget management.

### Technological Innovation
- OCR for accurate receipt data extraction  
- AES-256 encryption for data security  
- MFA and session management  
- Android app integrated with Firebase and AWS  

### Expected Impact
- Promotes financial literacy among youth  
- Empowers families to manage budgets  
- Encourages secure and responsible spending habits  

**Use Case Status:** Prototype complete, beta tested, pending public launch.

---

## 2.2 UN Sustainable Development Goals (SDGs)
- **Goal 4:** Quality Education – promotes financial literacy in children.  
- **Goal 12:** Responsible Consumption and Production – supports mindful spending and budgeting.

**Justification:** Equips youth and families with tools to manage spending, encouraging education and sustainability.

---

## 2.3 Partners
- **Development Team:** Built and tested the mobile app.  
- **Test Users:** Parents and children during UAT.  
- **AWS / Firebase:** Backend hosting and data storage.

---

## 3. Use Case Requirements

| ID | Description |
|----|--------------|
| REQ-01 | App must extract text from various receipt formats using OCR |
| REQ-02 | Store user data securely with AES-256 encryption |
| REQ-03 | Authenticate users using MFA and session management |
| REQ-04 | Display categorized expenses and budgets clearly |
| REQ-05 | Support Android versions 10–12 |
| REQ-06 | Handle blurry/misaligned receipts with correction options |
| REQ-07 | Deploy via CI/CD (GitHub Actions) |
| REQ-08 | Enable role-based access (parent/child) |

---

## 4. Sequence Diagram (Conceptual)

**Actors:** User (Parent/Child), Mobile App, OCR Module, Firebase DB, AWS Storage  

**Flow:**
1. User logs into app → Authenticates (MFA)  
2. User uploads receipt → Image sent to OCR module  
3. OCR extracts text → Parsed into expense data  
4. Data stored in Firebase → Receipt image in AWS S3  
5. Budget/expenses updated → Feedback shown on UI  
6. Parent views child’s expense summary → Notifications sent  

---

## 5. Expert Feedback & Proposed Solutions

| Question | Response / Solution |
|-----------|--------------------|
| Add loans and credit cards? | ✅ Possible. Allow manual entries, payment reminders, and balance tracking. |
| Ensure privacy? | ✅ Use AES-256 encryption, MFA, and only store last 4 digits of cards. |
| Models needed? | OCR, Image Processing, Classification, Recommendation, Prediction. |
| Current project status? | Prototype tested, UAT completed, improvements ongoing. |
| Connect with WhatsApp/Email? | ✅ Yes. Use APIs to import receipts or scan email attachments. |

---

## 6. Future Work
- Improve OCR for multi-language receipts  
- Expand to iOS & web versions  
- Integrate banking APIs  
- Add gamified savings goals  
- AI-based spending predictions  
- Partner with schools/NGOs for financial literacy  

---

## 7. References
- Smith, A. (2022). *Optical Character Recognition: Best Practices for Receipt Digitization.* TechJournal  
- *Deploying Mobile Apps with AWS Amplify.* AWS  
- *Mobile Application Security Verification Standard (MASVS).* OWASP  
- Nielsen, J. (2021). *Usability Testing Guidelines.* NNG  
- *Automating Deployment with GitHub Actions.* GitHub Docs  
