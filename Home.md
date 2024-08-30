**Project Overview: Email Automation with Nodemailer**
This Node.js script automates sending emails with an HTML table and an Excel file attachment generated from JSON data. It uses nodemailer for email delivery and xlsx for creating Excel files.

**Key Features**
Automated Emails: Sends emails programmatically with Gmail.
HTML Table: Converts JSON data into a styled HTML table for the email body.
Excel Attachment: Generates an Excel file from the same JSON data.
Use Case
Ideal for automating report distribution, such as sending test results or data summaries via email.

**How It Works**
Data Input: Reads JSON data from emailData.json.
HTML and Excel Generation: Creates an HTML table and Excel file from the data.
Email Sending: Configures and sends the email with the HTML table in the body and the Excel file as an attachment.