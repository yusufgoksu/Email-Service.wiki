# **Project Overview: Email Automation with Nodemailer**
This Node.js script automates sending emails with an HTML table and an Excel file attachment generated from JSON data. It uses nodemailer for email delivery and xlsx for creating Excel files.

## **Key Features**
1. Automated Emails: Sends emails programmatically with Gmail.
2. HTML Table: Converts JSON data into a styled HTML table for the email body.
3. Excel Attachment: Generates an Excel file from the same JSON data.

## # Use Case
Ideal for automating report distribution, such as sending test results or data summaries via email.

### ## **How It Works**
1. Data Input: Reads JSON data from emailData.json.
2. HTML and Excel Generation: Creates an HTML table and Excel file from the data.
3. Email Sending: Configures and sends the email with the HTML table in the body and the Excel file as an attachment.

# Conculusion

This project streamlines the process of sending formatted reports via email. By automating the generation of HTML tables and Excel files from JSON data, it reduces the manual effort required to prepare and distribute data-driven content. It’s a valuable tool for developers and teams looking to automate their reporting workflows.