# Kraftshala_01
Update || Kraftshala
Issue Description
Steps to Reproduce
Expected Behavior
Actual Behavior
Severity
Suggestion
Form allows invalid email
Go to “Apply Now” → Enter test@ in email field → Submit
Should show “Invalid email format” error
Form accepts and proceeds
Medium
Use stricter email validation
No error for empty required field
Go to “Get in Touch” → Leave all fields blank → Submit
Should show “Required field” errors
No error shown, form reloads
High
Add required field validation
Long input breaks layout
Enter 200+ characters in name field → Submit
Should wrap or truncate input
Layout breaks, text overflows
Medium
Limit character count or auto-wrap
Submit button not responsive on Firefox
Open “Apply Now” form in Firefox → Fill fields → Click Submit
Should submit form
Button does nothing
High
Fix browser compatibility for button click
Mobile layout overlaps
Open kraftshala.com on mobile → Scroll to form section
Should show clean layout
Fields overlap, hard to tap
Medium
Improve mobile responsiveness
No confirmation after form submission
Submit “Get in Touch” form
Should show success message
Page reloads with no feedback
Medium
Add confirmation message or redirect

