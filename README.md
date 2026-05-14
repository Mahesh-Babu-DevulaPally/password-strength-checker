Password Strength Checker

A Python-based Password Strength Checker application with a modern graphical user interface built using Tkinter. This application analyzes password security, estimates crack times, generates strong passwords, and checks whether passwords have appeared in known data breaches.

Overview

This application helps users create secure passwords by analyzing password complexity and strength using the zxcvbn library. It provides detailed security feedback, password generation features, and real-world breach detection through the Have I Been Pwned API.
Features
Simple GUI Interface: User-friendly desktop application built with Tkinter
Password Strength Analysis: Evaluates password strength using zxcvbn
Crack Time Estimation: Displays estimated time required to crack passwords
Common Password Detection: Checks against a dataset of commonly used passwords
Strong Password Generator: Generates secure random passwords of different lengths
Clipboard Support: Copy generated passwords directly to clipboard
Data Breach Detection: Checks whether passwords appeared in known breaches using the HIBP API
Responsive Design: Automatically adjusts window size based on screen resolution
Input Validation: Detects weak or incomplete passwords
Security Recommendations: Provides suggestions to improve password strength
HOW IT WORKS
Input Phase

Users enter a password into the application interface.

Password Analysis

The application evaluates:

Uppercase letters
Lowercase letters
Numbers
Special characters
Password length
Common password usage
Strength Evaluation

The zxcvbn library calculates:

Password strength score
Estimated crack times
Number of guesses required
Security feedback and suggestions
Password Generation

The application can generate strong random passwords with:

16 characters
24 characters
32 characters
Data Breach Check

The password is securely checked against the Have I Been Pwned database using SHA-1 hashing without exposing the actual password.

Result Display

Results are shown in a separate popup window with:

Strength level
Crack time estimates
Missing requirements
Security suggestions
Breach status
Installation

Clone or download the repository.

Install required packages:

pip install pillow requests pyperclip zxcvbn

Run the application:

python password_checker.py
Usage
Launch the Application

Run the Python file to open the GUI.

Enter Password

Type a password into the input field.

Check Strength

Click "Check Strength" to analyze the password.

View Results

The application displays:

Password strength level
Crack time estimates
Security warnings
Suggestions for improvement
Breach detection results
Generate Passwords

Select desired password length and click "Generate Passwords".

Copy Password

Choose a generated password and copy it directly to clipboard.
Technical Details
Password Analysis Engine

Library Used: zxcvbn

The application evaluates:

Entropy
Pattern predictability
Common word usage
Keyboard sequences
Dictionary attacks
Data Breach API

API Used: Have I Been Pwned Password API

Security Method:

SHA-1 hashing
k-Anonymity model
Secure password verification without sending the actual password
Password Generator

Generated passwords include:

Uppercase letters
Lowercase letters
Numbers
Special characters
Input Validation
Ensures password is not empty
Checks minimum length requirements
Detects missing character types
Identifies commonly used passwords
Error Handling
Handles API connection failures
Detects missing dataset files
Prevents invalid clipboard operations
Displays user-friendly error messages
Limitations
Requires internet connection for breach checking
Uses local common password dataset
GUI designed primarily for desktop environments
Passwords are analyzed locally but not permanently stored
Future Enhancements
Dark/Light mode support
Password history analysis
Multi-language support
Advanced password entropy visualization
Integration with password managers
Export password reports
Real-time typing analysis
Contributing

Contributions are welcome!
Feel free to submit pull requests or open issues for bug fixes and feature enhancements.