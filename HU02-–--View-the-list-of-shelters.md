# HU06 – Register a pet
> Luna A. Sandoval

## Description
As a visitor, I want to view the list of shelters and filter it by city and location so that I can find one close to me.

## Acceptance criteria
1. The list shows each shelter's name, city, and location.
2. There are two optional filters, city and location, which can be combined. A shelter must meet every filter provided.
3. The backend compares exact text ignoring case, not partial matches. The screen explains this with a help text.
4. If there are no registered shelters, "There are no registered shelters yet" is shown. If the filters match none, "No shelters found with those filters" and a button to clear the filters are shown.
5. Selecting a shelter opens its detail (HU03).
6. Any role can view the list.

Meets CT1 to CT4.

**CT1. Backend errors:** 404 and 412 responses are shown with the message returned by the backend (`apierror.message`) in a visible alert. The form keeps what the user typed.

**CT2. Screen states:** A loading indicator is shown while data is fetched. An empty list shows an explanatory message, because the backend answers 200 with an empty list rather than a message.

**CT3. Role permissions:** Create, edit, and delete actions are only shown to the roles authorized in each story. Every delete action asks for confirmation.

**CT4. Forms:** Required fields are marked and validated on the client before submitting. The backend still validates. Dates are shown as a day, without time.

## Mockups

<p align="center">
  <img src="https://github.com/user-attachments/assets/c23d51c6-569b-4f9c-9b3b-616f53fe13cd" alt="Mockup 1" width="80%">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/842db61a-e88e-4f44-9509-2611f0b8b28f" alt="Mockup 2" width="80%">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/47f3de47-d6dc-4fa5-aa0a-73f2d412b7a4" alt="Mockup 3" width="70%">
</p>

## Implementation Date
11/06/2026

Commit `7679fca`

## Jenkins and SonarQube State

<p align="center">
  <img src="https://github.com/user-attachments/assets/a840977c-a465-432e-a675-1433b6fc39f1" alt="Jenkins state" width="80%">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/bffe32b9-acf9-4d9c-8674-70b6e1048034" alt="SonarQube state" width="80%">
</p>

### Important Note
The issues reported by Sonar belong to the Veterinarians implementation. They are not related to the implementation of user stories 01, 03, and 06.

<p align="center">
  <img src="https://github.com/user-attachments/assets/b372df28-1d45-4b53-b9c4-bbee4f12e446" alt="Sonar issues in Veterinarians" width="70%">
</p>

## Frontend Page

<p align="center">
  <img src="https://github.com/user-attachments/assets/2570b6c6-048f-46df-90cd-34bf0f0cae76" alt="Shelter List view" width="90%">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/5e74cc5e-c758-46c1-93f9-ef2b2c25b791"  alt="Shelter List view1" width="90%">
</p>
