# HU01 – Register a shelter
> Luna A. Sandoval
## Description
As a shelter administrator, I want to register my shelter with its name, city, NIT and location so that I can manage its pets and events from the platform.
## Acceptance criteria:
1. The form asks for name, city, NIT and location. All four are required and marked as such.
2. The shelter is created with the authenticated user as the person responsible for its administration. The front sends the user's id in the users list, which the backend requires and does not return.
3. If a field is missing, the backend responds 412 with "Name cannot be null or empty", "City cannot be null or empty", "Location cannot be null or empty" or "Nit cannot be null or empty", and the message appears next to the field.
4. If the NIT is already used, "The nit is already registered for another shelter" is shown on the NIT field.
5. If another shelter has the same name, city and location, "A shelter already exists with the same name, city and location" is shown.
6. When created (201), a confirmation is shown and the user is redirected to the shelter detail (HU03).
7. Only users with the shelter administrator role see the register option.
8. Meets CT1 to CT4.

CT1. Backend errors: 404 and 412 responses are shown with the message returned by the backend (apierror.message) in a visible alert. The form keeps what the user typed.

CT2. Screen states: A loading indicator is shown while data is fetched. An empty list shows an explanatory message, because the backend answers 200 with an empty list rather than a message.

CT3. Role permissions: Create, edit and delete actions are only shown to the roles authorized in each story. Every delete action asks for confirmation.

CT4. Forms: Required fields are marked and validated on the client before submitting. The backend still validates. Dates are shown as a day, without time.

## Mock ups:

<p align="center">
  <img src="https://github.com/user-attachments/assets/325da129-06a5-4414-9e8a-79a12f1b30e3" alt="Mock up 1" width="520">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/8a646079-5a5e-46f5-935a-2c2cc046edb4" alt="Mock up 2" width="420">
</p>

### Implementation Date:
Advance on 10/31/2026
Commit 2311f76

### Jenkins and SonarQube State

<p align="center">
  <img src="https://github.com/user-attachments/assets/2ad704d5-079c-432f-8a72-d855d52c8ae2" alt="Jenkins and SonarQube state 1" width="650">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/f73976eb-19a6-46ca-80bd-855fe44120cc" alt="Jenkins and SonarQube state 2" width="650">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/06f339be-a4d2-49f4-865d-aa3607baac95" alt="Jenkins and SonarQube state 3" width="650">
</p>

## Page on Front

<p align="center">
  <img src="https://github.com/user-attachments/assets/fc777bbf-df2c-4b4a-b5c6-9bcad5a785f6" alt="Register Shleter view" width="90%">
</p>

# After dialogs Implementation:

<p align="center">
  <img src="https://github.com/user-attachments/assets/1568ad42-a1df-4e4d-a5d9-355b2da3a0e2" alt="Confirmation of shelter register" width="90%">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/c8f1116a-b0d8-4136-8472-72728807f41c" alt="Error dialog" width="90%">
</p>