# HU06 – View Shelter Details
> Luna A. Sandoval
## Description
As an adopter, I want to view a shelter's details, including its pets and events, so that I can get to know it before adopting or visiting.
## Acceptance criteria:
1. The shelter's name, city, NIT and location are shown.
2. The "Pets" section lists each pet's name, species, breed, age and size, with a link to its profile (HU08). The "Events" section lists each event's name, date, time and place, with a link to its detail (HU15).
3. If the shelter has no pets or events, each section shows its own empty-list message.
4. The front does not show adoptions, adopters, veterinarians, returns or requests, even if the response includes them, because they belong to other modules and roles.
5. If the shelter does not exist (404), "Shelter not found" is shown with a link back to the list. If the id is not valid (412), "Shelter id is not valid" is shown.
6. The shelter's administrator also sees the actions edit (HU04), delete (HU05), register pet (HU06) and create event (HU12).
- Meets CT1 to CT4.

CT1. Backend errors: 404 and 412 responses are shown with the message returned by the backend (apierror.message) in a visible alert. The form keeps what the user typed.

CT2. Screen states: A loading indicator is shown while data is fetched. An empty list shows an explanatory message, because the backend answers 200 with an empty list rather than a message.

CT3. Role permissions: Create, edit and delete actions are only shown to the roles authorized in each story. Every delete action asks for confirmation.

CT4. Forms: Required fields are marked and validated on the client before submitting. The backend still validates. Dates are shown as a day, without time.

## Mock ups:

<p align="center">
  <img src="https://github.com/user-attachments/assets/ac4ff14d-d1a7-4b02-a374-1b31e77a85aa" alt="Mock up 1" width="520">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/106c0c9d-f86a-4e35-95ad-7e848c82d3c4" alt="Mock up 2" width="520">
</p>

### Implementation Date:
Advance on 11/08/2026
Commit 4c295e1

### Jenkins and SonarQube State

<p align="center">
  <img src="https://github.com/user-attachments/assets/1942abdb-6281-4804-ad00-bb7cee811f35" alt="Jenkins and SonarQube state 1" width="650">
</p>


## Page on Front

<p align="center">
  <img src="https://github.com/user-attachments/assets/d72db068-bb0e-4d0b-b404-880e795344cd" alt="Shelter Details view 1" width="90%">
</p>

