# Component Documentation

Overall, the general purpose of `components/` is to reduce the amount of repeated code, taking advantage of DRY principles by using tailwind to custom styles as the single source of truce. Any variations will be handled in the component itself and defined as props.

## `Button.jsx`

Takes a `prompt` and `clickHandler` as input, and has its own styling.

## `ConfirmationModal.jsx`

Is meant to be used to display the form data after the user taps "Finished?" to make sure that the information is correct. 

Props: 
- `data`: an object of the data entry that is being built by the form
- `completeCapture`: a function that is called if all the data is correct
- `setConfirmationModalIsOpen`: a setter function from a `useState` hook to tell the form to close the modal when 'Go Back' is pressed
- `modalType`: a string describing which type of modal to display, can be one of the following: `lizard, amphibian, arthropod, mammal, snake`

`displayData()` is a method that will dynamically display the modal contents based on the `modalType`. It works by first instantiating an array called `outputArray`, which will be an array of `<p>` tags representing each `dataPoint` (ex: speciesCode, mass, etc.). All branches of the if conditional comparing `modalType` to different strings are basically the same, except in the case of arthropod: it will make an additionally loop through every arthropod type of `arthropodData`, and will only display the data if it is greater than 0 (requested by the sponsor to increase readability)

## `Dropdown.jsx`

Is meant to provide a reusable component to display a list of options to the user.

Props: 
- `value`: a string representing the answer choice that the user has selected
- `setValue`: a setter function to update the value that the user is selecting
- `value` and `setValue` are meant to be the return values of a `useState` invocation
- `placeHolder`: a string representing the placeholder to display prior to the user selecting a value
- `options`: an array of string representing all the possible answer choices that a user has to select from
- `error`: a string representing the error message to display 
- `clickHandler`: a method that is called when an option is selected

Side note:

- The error message is only rendered if `error` is a non-empty string.

## `FormWrapper.jsx`

This component simply provides some consistent styling to all forms in the application. To see how it is used, see any of the files that end in `...Entry.jsx` and it will be wrapping the entire component.

## `Navbar.jsx`

This component is on the top of the screen throughout the entire lifecycle of the application, displaying where the user is currently in the application. In addition, this component is also in charge of opening and closing the navigation pane (hamburger icon in the top left of the screen), as well as telling the application where to go when an option is pressed.

## `Notification.jsx`

This component is in charge of notifying the user of any messages that the developer wishes to communicate. As defined in the `useEffect` snippet,
```
useEffect(() => {
    if (notification !== '') {
        controls.start("visible").then(() => controls.start("hidden")).then(() => setNotification(''))
    }
  }, [ notification ])
```
when the notification is changed to something besides an empty string, the notification component will animate in and out, then will set the notification text back to an empty string. 

## `NumberInput.jsx`

This component allows the user to input numbers with various input validations enforced, depending on the props passed in.

Props: 
- `label`: a string representing the text that sits right on top of the input box
- `value`: a string representing the user's input
- `setValue`: a function to change the value depending on user input and input validation
- `placeholder`: a string representing the placeholder to display until the user inputs something that passes specified input validation
- `inputValidation`: a string representing the specific type of input validation to enforce (the specific input validations are pre-specified in the component body)
- `upperBound`: a number representing the upperBound (inclusive) that the user's input cannot be over (if specified)
- `error`: a string representing the error message
- `isDisabled`: a boolean that tells the component if a user is allowed to input anything or not

Note:
- `createInputValidator(value: string, upperBound: string): object` takes in the user's value and an upper bound (optional) and returns an object that contains various keys and their corresponding conditionals that represent various pre-specified input validations to enforce. The `inputValidation` prop is used in the `onChange` handler to determine which conditional to enforce, and if all conditionals pass, then the user's input is accepted into the application.
- If an `error` is a non-empty string, then the entire component will be outlined in a red border and the error text will show in red as well to tell the user what they need to correct.

## `PlusMinusButtons.jsx`

This component is a wrapper that displays a + and - svg on either side of a number input to increment and decrement the value. 

Props: 
- `children`: the component to be rendered inside of this one
- `onNumberChange`: a method to be called with either (1) or (-1) when either one of the buttons are tapped

Notes:
- to see this component in action, see `NewArthropodEntry.jsx`

## `SingleCheckbox.jsx`

As the name implies, this component displays some text and a checkbox, allowing the user to give a boolean response.

Props:
- `prompt`: the text to display by the checkbox
- `value`: the value part of `useState` to represent the checkbox state, will either be true or false
- `setValue`: the setter part of `useState` to represent the checkbox state

When the checkbox is tapped, the `onChange` handler will set the state of `value` to be the opposite of what it was before, so true will be changed to false, and false to true.

## `TextInput.jsx`

This component allows the user to input text, and comes prestyled.

Props: 
- `prompt`: the text to be displayed above the input box
- `placeholder`: the text to display inside the checkbox prior to the user typing in anything
- `value`: the value of the text that the user has typed in
- `setValue`: a function to change the text value of the input
- `onChangeHandler`: a function that is called every time the state of the input has changed
- `maxLength`: optional value to specify the maximum length allowed, defaults to 100 characters
- `error`: the error string that is displayed only when it is non-empty

## `ToeCodeInput.jsx`

This custom component allows the user to enter toe clip codes for lizard entries. It basically is in charge of making sure that the user doesn't enter invalid data and can optionally show a table of previous lizard entries for a particular toe code if the `isRecapture` checkbox is checked.

Props:
- `toeCode`: a string representing the toe code that the user has selected
- `setToeCode`: a setter function for changing the state of `toeCode`
- `speciesCode`: a string representing the user selected species code
- `isRecapture`: a boolean that is true if the lizard is a recapture, or false if it is not
- `setIsRecapture`: a setter function for changing the state of `isRecapture`

Notes on state:
- `selected` is in charge of updating the UI for if each of the corresponding buttons (a, b, c, d, 1, 2, 3, 4, 5) are "selected", meaning that the use has clicked them last.
- `errorMsg` is a custom variation of `Notification` built right inside of this component that has different styling and is updated whenever the user tries to enter something incorrectly.
- `isValid` is a boolean that tells the application if the entered toe clip code is valid or not
- `currentData` is an object representing the current session in progress
- `recaptureHistoryIsOpen` tells the application if it should open the recapture history modal or not
- `historyButtonText` is dynamic because it is set to "Querying..." when tapped to give the user feedback that the application is currently finding all the previous lizard entries with the entered toe clip code when tapped
- `previousLizardEntries` is an array of all previous lizard entries with the same toe clip code, site, array, and species code.
- `environment` will either be 'test' or 'live' and is for testing
- `setNotification` is in charge of changing `Notificaiton.jsx` state for the entire form

Notes on functions: 
- `useEffect`: this will check if the toeClipCode is valid every time `toeCode` or `isRecapture` changes state
- `triggerErrorMsgAnimation(msg)` takes an error message as a parameter and will cycle the error message animation
- `formattedToeCodes` will make the toe clip code have dashes in it for better readability (similar to phone numbers), but the dashes aren't actually stored as data
- `generateNewToeCode()` is called when `Generate New` is tapped. If the user has typed in a C4 or D4 and then tapped generate, this will notify the user that the app does not generate toe codes with C4 or D4, will throw away what the user has typed in and will generate a new toe code instead. This functionality was explicitly desired by the sponsor. If the toe code does not include C4 or D4, then the application will fetch all the lizards from the local database that are in that site, array, and match the species code, and will store their toe clip codes in an array called `toeCodesArray` for later use (these cannot be used if the lizard is not a recapture). After that, the application will fetch all possible toe codes from the answer set collection in the local database. Then, the application will iterate through the possible toe codes, and if the toe code is not already taken (is not in the `toeCodesArray`), and does not contain `C4` or `D4`, then it will set that as the toe clip code to use, and will deselect all the buttons. This method of iterating through the answer set toe codes allows the developer to specify in which order the application should use toe clip codes, as we want to use the single codes first, then grow alphabetically from there, and that order is already specified in the toe code document in the `AnswerSet` collection.
- `checkToeCodeValidity()` is called every time `toeCode` or `isRecapture` changes state and will do some basic checks to make sure that the toe code is at least 2 characters long and is an even number of characters, then will see if that toe code has been taken already by querying the local database. If it has been taken (the query returns a non-empty array of documents) and `isRecapture` is true, then that toe code is valid, otherwise if it has been taken and `isRecapture` is false, then that toe clip code is not valid. It will also inform the user accordingly through the use of the error message animation.
- `handleClick(source)` is a function that is called every time one of these buttons (`A, B, C, D, <, 1, 2, 3, 4, 5`) are pressed. It will handle all the logic with validating the user input, making sure that toe codes begin with a letter, consist of only 1 kind of letter, that numbers only come after letters, handles backspacing, and will change the UI accordingly to be as responsive as possible. 
- `findPreviousLizardEntries()` is called when the "History" button is tapped, and will find all lizards with the specified toe clip code, site, array, and species code from the local database and will display them in a table. 
- The variants are for controlling framer motion's animations.
- The label array and keys are for displaying the table shown when `findPreviousLizardEntries` is tapped.

Depending on the orientation of the phone, there is a `PortraitTable` and a LandscapeTable` that can be rendered when `findPreviousLizardEntries()` is tapped.
