Welcome to the json wiki!


Overview
This Python script collects user input to generate a privacy policy in both JSON and HTML formats. It ensures a valid email is provided and asks about data collection, usage, storage, and cookie preferences.

How It Works
User Input

The script asks for company details, including name, email, and data-related policies.
It also asks whether cookies should be stored.
Email Validation

The function get_valid_email() ensures the email contains "@" and "." before proceeding.
Saving Data

The collected data is stored in a JSON file (privacy_template.json) for reference.
Generating HTML

An HTML file (privacy_template.html) is created using a template.
The collected information is dynamically inserted into the HTML structure.
Final Output

The script successfully saves and generates both files, confirming completion with a message.
Usage
Run the script in Python.
Provide the required details.
The privacy policy files will be saved automatically.
This script helps companies easily create a basic privacy policy in a structured format. 🚀