⭐ Automated Parent Notification System for Student Test Results (n8n)
==================================================================

An event-driven n8n automation workflow that monitors student test results stored in Google Sheets and automatically emails parents when results are published. The system ensures data validation, delivery tracking, and zero duplicate notifications by writing email status back to the source spreadsheet.

⭐ Workflow File  
Best Brains Student Test Results Parent Email Notification System.json

---

⭐ Key Features
---------------

⭐ Real-time Google Sheets monitoring  
⭐ Automated parent email notifications  
⭐ Built-in data validation layer  
⭐ Duplicate email prevention  
⭐ Email delivery timestamp logging  
⭐ Failure handling for incomplete records  

---

⭐ System Architecture
---------------------

Google Sheets  
   ↓  
n8n Trigger  
   ↓  
Validation & Mapping  
   ↓  
Email Formatting  
   ↓  
Gmail Delivery  
   ↓  
Google Sheets Update  

---

⭐ Workflow Logic
----------------

⭐ Google Sheets Trigger  
Monitors the student results spreadsheet for new or updated rows.

⭐ Data Normalization  
Maps spreadsheet columns into standardized variables used across the workflow.

⭐ Validation Layer  
Blocks execution if:
- Parent email is missing
- Score is missing
- Status field is empty

⭐ Email Generation  
Creates a personalized email subject and body using student data.

⭐ Email Dispatch  
Sends the email using Gmail OAuth authentication.

⭐ Post-Send Logging  
Updates the Google Sheet with:
- Email recipient
- Email sent timestamp

⭐ Failure Handling  
Logs invalid or incomplete rows for debugging and follow-up.

---

⭐ Required Google Sheet Columns
-------------------------------

| ⭐ Column Name | ⭐ Description |
|--------------|---------------|
| Student Name | Student full name |
| Parent Email | Parent/guardian email |
| Subject | Assessment subject |
| Score | Student score |
| Status | Result status |
| Feedback | Optional remarks |
| Email Sent | Auto-generated |
| Email Sent Timestamp | Auto-generated |

⚠️ Column headers must match exactly.

---

⭐ Credentials Required
----------------------

⭐ Google Sheets OAuth2  
Read/write access to the spreadsheet

⭐ Gmail OAuth2  
Email account used to send notifications

---

⭐ Getting Started
-----------------

⭐ Import the workflow JSON into n8n  
⭐ Configure Google Sheets and Gmail credentials  
⭐ Verify spreadsheet ID and sheet name  
⭐ Confirm column headers match the schema  
⭐ Activate the workflow  

---

⭐ Customization Options
-----------------------

⭐ Convert email body to HTML  
⭐ Add CC / BCC recipients  
⭐ Route failures to an audit spreadsheet  
⭐ Add score-based conditional logic  
⭐ Integrate SMS or WhatsApp notifications  

---

⭐ Use Cases
-----------

⭐ Tutoring centers  
⭐ After-school programs  
⭐ Test preparation institutes  
⭐ Small schools without a full SIS  

---

⭐ Why This Project Stands Out
-----------------------------

⭐ Real-world automation engineering  
⭐ Event-driven workflow design  
⭐ Robust data validation and fault tolerance  
⭐ OAuth-based API integrations  
⭐ End-to-end reliability  

Ideal for GitHub portfolios, internships, hackathons, and college applications.

---

⭐ License
---------

This project is intended for educational and internal operational use.  
You are free to modify and adapt it for your organization.
