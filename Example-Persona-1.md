# Persona 1

# Background
Vincent Di Paola is a 55-year-old small business owner. He runs a local grocery store and has been working in the business world for over 30 years. While he's been successful in managing his business, Vincent isn't particularly tech-savvy and often feels overwhelmed by new technology. However, he wants to learn more about how AI can help streamline operations, particularly in areas like inventory management and customer service.

# Initiative
Enable non-technical small business owners to access and understand AI resources to enhance their business operations. 

# Epic
Develop a secure and straightforward registration and login system for non-technical users to access beginner-friendly AI content 

# Story - User Registration
Vincent wants an easy and secure way to register on the AI resource website so that he can start learning how AI can benefit his business.

    First, Vincent visits the AI resource website, where the homepage prominently features a "Sign Up to Learn About AI" section. This section briefly explains how AI can help businesses like his.

    Second, after reading the homepage information, Vincent clicks the "Sign Up" button located at the top-right corner of the page. This button directs him to the registration page

    Third, on the registration page, the form includes fields for his full name, email address, and password.

# Acceptance Criteria (Technical Specifications):
### Registration Form Requirements
•	The form includes fields for full name, email address, and password.

•	Real-time validation for each field with clear, user-friendly error messages.
### Email Validation
•	Checks for proper email format 
### Password Requirements
•	Minimum 8 characters, at least one uppercase letter, one number, and one special character.

•	A checkbox for agreeing to terms of service and privacy policy.
### Post-Registration Process
•	An automated welcome email is sent within 5 minutes, including a confirmation link.

•	The confirmation link expires after 48 hours.

•	Account remains inactive until email is confirmed.
### Testing
•	Verify that incomplete forms prompt appropriate error messages.

•	Test that valid registrations result in a confirmation email being sent.

•	Ensure that the confirmation link activates the account upon clicking.

•	Ensures passwords of 7 characters or fewer are rejected 
