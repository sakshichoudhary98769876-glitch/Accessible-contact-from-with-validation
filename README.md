# Accessible-contact-from-with-validation
1. Overview
This task builds a contact form (Name, Email, Subject, Message) that works reliably for everyone—including keyboard-only users, screen-reader users, and visitors checked by automated accessibility audits.  
2. What Was Implemented
Structure & Labels: Every input has an explicit <label for="..."> and autocomplete hints where applicable so assistive tools announce each field clearly.  
Validation Rules: JavaScript checks required values, minimum lengths (Name ≥ 2 chars, Message ≥ 10 chars), and email format on blur, typing (once invalid), and submit.  
Screen-Reader Support: Each field connects to its error container via aria-describedby, toggles aria-invalid, and announces form-wide outcomes in a polite role="status" live region.  
Keyboard & Visual Ergonomics: Uses native <form> submission, :focus-visible outlines, high-contrast error/success states, and moves focus automatically to the first invalid field on failed submit.  
