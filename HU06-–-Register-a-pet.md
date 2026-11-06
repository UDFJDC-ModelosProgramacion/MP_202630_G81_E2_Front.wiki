# HU06 – Register a pet
> Luna A. Sandoval
## Description
As a shelter administrator, I want to register a pet together with its arrival event so that it can be offered for adoption.
## Acceptance criteria:
1. The form asks for name, species, breed, age, sex, size, health status, admission date, compatibility with children, compatibility with other pets, activity level and required space. All are required.
2. Description, temperament and specific needs are optional, because they may be unknown in a rescue. If they are left empty the pet is still created.
3. Species, sex, size, activity level and required space are chosen from lists with fixed values, because the backend compares text. Compatibility with children and with other pets is chosen with yes or no.
4. The pet is linked to the administrator's shelter (the front sends shelter.id). If the shelter is missing, "Pet must be associated with an existing shelter" is shown. If the shelter does not exist, the 404 "The shelter with the given id was not found" is shown.
The admission date cannot be in the future. The date picker stops at today and, if a future date is sent, "Admission date cannot be a future date" is shown.
5. The form requires at least one arrival event with date, type and description, for example a street rescue or a birth at the shelter, and allows adding more. Without an event, "A pet must be registered with at least one medical event describing its arrival at the shelter" is shown.
6. If a required field is missing, the backend message (for example "Pet name cannot be null or empty", "Age cannot be null" or "Activity level cannot be null or empty") appears next to the field.
7. If the shelter already has a pet with the same name, species and admission date, "A pet with the same shelter, name, species and admission date already exists" is shown.
8. When created (201), a confirmation is shown and the pet's profile opens (HU08).
9. Only the shelter administrator sees the register option.
- Meets CT1 to CT4.

CT1. Backend errors: 404 and 412 responses are shown with the message returned by the backend (apierror.message) in a visible alert. The form keeps what the user typed.

CT2. Screen states: A loading indicator is shown while data is fetched. An empty list shows an explanatory message, because the backend answers 200 with an empty list rather than a message.

CT3. Role permissions: Create, edit and delete actions are only shown to the roles authorized in each story. Every delete action asks for confirmation.

CT4. Forms: Required fields are marked and validated on the client before submitting. The backend still validates. Dates are shown as a day, without time.

## Mock ups:

<p align="center">
  <img src="https://github.com/user-attachments/assets/9805fc7e-b886-4a4d-a67b-78e84e9c1646" alt="Mock up 1" width="520">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/efc78d8f-b09f-4249-bd6c-e85476470a80" alt="Mock up 2" width="380">
</p>

### Implementation Date:
Advance on 10/30/2026
Commit 76fdc11

### Jenkins and SonarQube State

<p align="center">
  <img src="https://github.com/user-attachments/assets/1942abdb-6281-4804-ad00-bb7cee811f35" alt="Jenkins and SonarQube state 1" width="650">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/0353d3c6-63f5-42ac-b187-73cf9292c640" alt="Jenkins and SonarQube state 2" width="650">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/a177f6b7-2c05-4a30-872b-0ac07d902cc4" alt="Jenkins and SonarQube state 3" width="650">
</p>

## Page on Front

<p align="center">
  <img src="https://github.com/user-attachments/assets/c0a65303-bab0-41c8-a067-0798043c1d09" alt="Pet registration view 1" width="90%">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/f036891b-3439-4d03-9994-817cbf151e57" alt="Pet registration view 2" width="90%">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/ba9e03d6-1c56-41c2-9490-0cc4c925e05b" alt="Pet registration view 3" width="90%">
</p>
## After dialogs Implementation:

<p align="center">
  <img  alt="image" src="https://github.com/user-attachments/assets/6eee923f-7723-4f83-9498-f83f308edec7" width="90%">
</p>