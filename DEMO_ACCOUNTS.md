# eKapitan Prototype Demo Accounts

These seed accounts can be used to log into the frontend prototype to demonstrate the different portal views. 
The prototype frontend's auth logic uses simple string matching on the email to determine the simulated user role.

## 1. Resident / Citizen
- **Email:** `juan.delacruz@b4a.gov.ph`
- **Password:** `password123` (or any string)

## 2. Barangay Staff / Admin
- **Email:** `staff.desk@b4a.gov.ph`
- **Password:** `password123` (or any string)

## 3. Barangay Official / Captain
- **Email:** `official.admin@b4a.gov.ph`
- **Password:** `password123` (or any string)

### Notes for Presenters:
- Passwords are not strictly validated in the prototype frontend, any text will work.
- To log in as **Staff**, the email must contain the word `staff`.
- To log in as an **Official**, the email must contain the word `official` or `captain`.
- Any other email format will default to the **Citizen/Resident** role.
- Completing the "Create Account" or "Forgot Password" OTP flows will also automatically sign you in as a Citizen.
