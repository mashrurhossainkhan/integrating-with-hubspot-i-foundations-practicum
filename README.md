Integrating With HubSpot I: Foundations Practicum

This repository contains my submission for the Integrating With HubSpot I: Foundations Practicum.

The purpose of this project is to demonstrate how to build a Node.js application that integrates with the HubSpot CRM using HubSpot public APIs, following recommended best practices.

📌 Project Overview

This Node.js application allows users to:

View CRM records on a homepage

Create new CRM records using a form

Automatically redirect back to the homepage after record creation

The application uses the HubSpot Contacts object as permitted by the practicum instructions, along with three custom contact properties.

🛠️ Technologies Used

Node.js

Express

Axios

Pug (templating engine)

dotenv

HubSpot CRM API

🔧 Custom Properties Used

The following custom contact properties were created and used in this project:

custom_property_1 (string)

custom_property_2 (string)

custom_property_3 (string)

These properties are used to create and display CRM records in the application.

🧭 Application Routes

The application includes the following routes:

GET /
Retrieves CRM contact records from HubSpot and displays them on the homepage.

GET /update-cobj
Renders a form that allows users to create a new CRM record.

POST /update-cobj
Sends form data to the HubSpot API to create a new CRM record and redirects back to the homepage.

🔐 Authentication & Security

This application uses a HubSpot Private App access token for authentication.

The token is loaded using environment variables

The token is not committed to the repository

The .env file is included in .gitignore

📋 HubSpot List View Link

Below is the link to the list view of the object used in this practicum (from my developer test account):

https://app.hubspot.com/contacts/<TEST_ACCOUNT_ID>/objects/0-1/views/all/list

Replace <TEST_ACCOUNT_ID> with your actual HubSpot test account ID.

▶️ How to Run the Project Locally

Clone the repository:

git clone <repository-url>

Install dependencies:

npm install

Create a .env file in the project root:

PRIVATE_APP_ACCESS=your_hubspot_private_app_token

Start the application:

node index.js

Open your browser and visit:

http://localhost:3000

✅ Practicum Requirements Checklist

Node.js application using Express

Axios used for HubSpot API calls

Three application routes implemented

Two Pug templates (homepage and form)

CRM record creation via POST request

Redirect after record creation

Developer test account used

Three custom contact properties created

No private tokens committed to the repository

Public GitHub repository with meaningful commit history

📝 Notes

This project was created solely for the Integrating With HubSpot I: Foundations Practicum and follows all instructions and requirements provided by HubSpot Academy.
