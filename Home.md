Project Overview: Email Automation with Nodemailer
Introduction
This project is a Node.js script designed to automate the process of sending emails with dynamically generated content. Specifically, it reads data from a JSON file, converts this data into a formatted HTML table, and creates an Excel file as an attachment. The script then sends an email that includes the HTML table in the body and the Excel file as an attachment using the nodemailer package.

Key Features
Automated Email Sending: The script uses the nodemailer package to send emails programmatically without manual intervention. It supports Gmail and can be adapted to work with other email services.

HTML Table Generation: The script reads data from a JSON file and dynamically generates an HTML table. This table is included in the body of the email, making it easy to visualize the data at a glance.

Excel File Attachment: In addition to the HTML table, the script creates an Excel file from the same JSON data using the xlsx package. This file is attached to the email, allowing recipients to analyze the data further in spreadsheet software.

Configurable and Extensible: The project is designed to be easily configurable. You can update email credentials, recipient addresses, and other settings directly in the script. The JSON data structure can also be modified to fit different use cases.

Use Case
This script is particularly useful for scenarios where you need to automate the reporting of test results, financial summaries, or any other data-driven content. For example, it can be used in a CI/CD pipeline to automatically send test results to stakeholders after each test run.

How It Works
Data Input: The script starts by reading data from a emailData.json file. This file contains the information that will be included in the email.

HTML Table Generation: The script converts the JSON data into an HTML table format, applying basic styling to ensure it is readable in most email clients.

Excel File Creation: Using the xlsx package, the script generates an Excel file from the same JSON data, which is saved in the project directory.

Email Configuration: The email content, including the HTML table and the Excel attachment, is prepared. The nodemailer package is configured with your email credentials to send the email through Gmail.

Email Sending: Finally, the script sends the email to the specified recipient(s) with the HTML table embedded in the body and the Excel file attached.

Conclusion
This project streamlines the process of sending formatted reports via email. By automating the generation of HTML tables and Excel files from JSON data, it reduces the manual effort required to prepare and distribute data-driven content. It’s a valuable tool for developers and teams looking to automate their reporting workflows.
