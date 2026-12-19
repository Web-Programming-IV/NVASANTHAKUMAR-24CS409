# EXPERIMENT 05

## Title
Form Validation and Error Handling in React

## Aim
To validate user input in React forms and show clear error messages, both before submission and when the server rejects the data.

## Algorithm
1. Create a form with required fields (regNo, make, year, phone).
2. Keep an errors object in state.
3. Validate each field on change or submit (required, format, range).
4. Show the error message below the field.
5. Disable the submit button while the form is invalid.
6. If the server returns a 400 with an errors array, map each message to its field.
7. Show a banner for unexpected errors.

## Software Required
Node.js / React / Vite / Express.js

## Program

**client/src/App.jsx (validation, simplified)**
```javascript
function validate(form) {
  const errors = {};
  if (!form.regNo) errors.regNo = 'Registration number is required';
  if (!form.make) errors.make = 'Make is required';
  if (form.year && (form.year < 1950 || form.year > 2100))
    errors.year = 'Year must be between 1950 and 2100';
  if (form.phone && !/^\d{10}$/.test(form.phone))
    errors.phone = 'Phone must be exactly 10 digits';
  return errors;
}

const errors = validate(form);
const isValid = Object.keys(errors).length === 0;

<button type="submit" disabled={!isValid || saving}>Save</button>
```

**Server error mapping (simplified)**
```javascript
if (res.status === 400 && data.errors) {
  const fieldErrors = {};
  data.errors.forEach(e => (fieldErrors[e.field] = e.message));
  setErrors(fieldErrors);
}
```

## Output
1. Empty form submit: inline errors under each required field
<img width="1902" height="963" alt="image" src="https://github.com/user-attachments/assets/cb07355c-8056-4e36-9a99-34b76b72d011" />

2. Phone with 5 digits: "Phone must be exactly 10 digits"<img width="1905" height="977" alt="image" src="https://github.com/user-attachments/assets/63bf2b8e-af44-42af-ba1b-0de849d92ee8" />

3. Duplicate registration number: server error shown against the regNo field
<img width="1905" height="977" alt="image" src="https://github.com/user-attachments/assets/962be9ee-3f97-4e09-baf0-e83557785ec7" />


## Result
Client-side validation prevents invalid input, and server-side validation errors are shown next to the matching fields.

## Date of Submission
19/12/2026
