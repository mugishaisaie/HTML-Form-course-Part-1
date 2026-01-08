## TODAY LESSON IS _HTML Forms – Full Course 1_

By the end of this course, You will be able to :

- Understand how HTML forms work to send and collect data

- Know every input type, attribute, and best practice

- Build clean, accessible, and modern form layouts

- Connect forms with CSS and JavaScript (for validation or interactivity)

## Introduction to HTML Forms

Topics:

What is a form and why it’s used

How forms send data (to backend, API, email, etc.)

Basic form structure

Phase 1: Business Context
Why are we learning this? Before writing code, we must understand the business goal. HTML forms are the primary way websites collect data from users.

Business Function: Forms are used to send data to a backend server, API, or email.

Real-world Examples: Login pages, newsletter signups, checkout processes, and customer surveys.

Goal: To build clean, accessible layouts that effectively collect user information.
Example:

<form action="/submit" method="POST">
  <label for="name">Name:</label>
  <input type="text" id="name" name="username">
  <input type="submit" value="Send">
</form>

Key Points:

- <form> wraps all form elements

- action defines where data goes

- method defines how it’s sent (GET or POST)

# Let's Start with Understanding the HTML <label> Element

When building forms, users need to know what each input is for — for example, whether it’s for “Name,” “Email,” or “Password.”
That’s where the <label> tag comes in.

💡 The <label> element defines a caption for a form input (like text box, checkbox, radio, etc.).

It’s small but very important for usability and accessibility — especially for screen readers and mobile devices.

2. Basic Syntax
   Example:
   <label for="username">Username:</label>
   <input type="text" id="username" name="username">

Explanation:

The _for_ attribute connects the label to an input with the same id.

When the user clicks on the label text (“Username”), the input box automatically gets focus — that’s what makes it user-friendly!

## Input Elements

The <input> tag and its different types

name, id, value, and placeholder attributes

Self-closing tag behavior

Example:

<input type="text" name="username" placeholder="Enter your name">

Common Types:

- Type : Purpose
- text : Single-line text input
- password: Hidden characters for passwords
- email: Email input with validation
- number: Numeric values
- date :Date picker
- color: Color selector
- file :File upload
- hidden: Invisible data field

## HTML Input Types

Here are the different input types you can use in HTML:

<input type="button">
<input type="checkbox">
<input type="color">
<input type="date">
<input type="datetime-local">
<input type="email">
<input type="file">
<input type="hidden">
<input type="image">
<input type="month">
<input type="number">
<input type="password">
<input type="radio">
<input type="range">
<input type="reset">
<input type="search">
<input type="submit">
<input type="tel">
<input type="text">
<input type="time">
<input type="url">
<input type="week">

### Let's See Examples and How it works

Tip: The default value of the type attribute is "text".

1 .Input Type Text
<input type="text"> defines a single-line text input field:

Example

<form>
  <label for="fname">First name:</label><br>
  <input type="text" id="fname" name="fname"><br>
  <label for="lname">Last name:</label><br>
  <input type="text" id="lname" name="lname">
</form>
This is how the HTML code above will be displayed in a browser:

First name:

Last name:

2. Input Type Password
   <input type="password"> defines a password field:

Example

<form>
  <label for="username">Username:</label><br>
  <input type="text" id="username" name="username"><br>
  <label for="pwd">Password:</label><br>
  <input type="password" id="pwd" name="pwd">
</form>
This is how the HTML code above will be displayed in a browser:

Username:

Password:
The characters in a password field are masked (shown as asterisks or circles).

3. Input Type Submit
   <input type="submit"> defines a button for submitting form data to a form-handler.

The form-handler is typically a server page with a script for processing input data.

4. Input Type Reset
   <input type="reset"> defines a reset button that will reset all form values to their default values:

Example

<form action="/action_page.php">
  
  <input type="submit" value="Submit">
  <input type="reset" value="Reset">
</form>

If you change the input values and then click the "Reset" button, the form-data will be reset to the default values.

5. Input Type Radio
   <input type="radio"> defines a radio button.

Radio buttons let a user select ONLY ONE of a limited number of choices:

Input Type Checkbox
<input type="checkbox"> defines a checkbox.

Checkboxes let a user select ZERO or MORE options of a limited number of choices.

7.  <input type="button"> defines a button:

Example
<input type="button" onclick="alert('Hello World!')" value="Click Me!">

8. Input Type Color
   The <input type="color"> is used for input fields that should contain a color.

Depending on browser support, a color picker can show up in the input field.

Example

<form>
  <label for="favcolor">Select your favorite color:</label>
  <input type="color" id="favcolor" name="favcolor">
</form>

9. Input Type Date
   The <input type="date"> is used for input fields that should contain a date.

Depending on browser support, a date picker can show up in the input field.

Example

<form>
  <label for="birthday">Birthday:</label>
  <input type="date" id="birthday" name="birthday">
</form>
You can also use the min and max attributes to add restrictions to dates:

Example

<form>
  <label for="datemax">Enter a date before 1980-01-01:</label>
  <input type="date" id="datemax" name="datemax" max="1979-12-31"><br><br>
  <label for="datemin">Enter a date after 2000-01-01:</label>
  <input type="date" id="datemin" name="datemin" min="2000-01-02">
</form>

11. Input Type Datetime-local

    The <input type="datetime-local"> specifies a date and time input field, with no time zone.

Depending on browser support, a date picker can show up in the input field.

Example

<form>
  <label for="birthdaytime">Birthday (date and time):</label>
  <input type="datetime-local" id="birthdaytime" name="birthdaytime">
</form>

12. Input Type Email
    The <input type="email"> is used for input fields that should contain an e-mail address.

Depending on browser support, the e-mail address can be automatically validated when submitted.

Some smartphones recognize the email type, and add ".com" to the keyboard to match email input.

Example

<form>
  <label for="email">Enter your email:</label>
  <input type="email" id="email" name="email">
</form>

13. Input Type Image
    The <input type="image"> defines an image as a submit button.

The path to the image is specified in the src attribute.

Example

<form>
<input type="image" src="img_submit.gif" alt="Submit" width="48" height="48">
</form>

13. Input Type File
    The <input type="file"> defines a file-select field and a "Browse" button for file uploads.

Example

<form>
  <label for="myfile">Select a file:</label>
  <input type="file" id="myfile" name="myfile">
</form>

14. Input Type Hidden
    The <input type="hidden"> defines a hidden input field (not visible to a user).

A hidden field lets web developers include data that cannot be seen or modified by users when a form is submitted.

A hidden field often stores what database record that needs to be updated when the form is submitted.

Note: While the value is not displayed to the user in the page's content, it is visible (and can be edited) using any browser's developer tools or "View Source" functionality. Do not use hidden inputs as a form of security!

Example

<form>
  <label for="fname">First name:</label>
  <input type="text" id="fname" name="fname"><br><br>
  <input type="hidden" id="custId" name="custId" value="3487">
  <input type="submit" value="Submit">
</form>

15. Input Type Month
    The <input type="month"> allows the user to select a month and year.

Depending on browser support, a date picker can show up in the input field.

Example

<form>
  <label for="bdaymonth">Birthday (month and year):</label>
  <input type="month" id="bdaymonth" name="bdaymonth">
</form>

16. Input Type Number
    The <input type="number"> defines a numeric input field.

You can also set restrictions on what numbers are accepted.

The following example displays a numeric input field, where you can enter a value from 1 to 5:

Example

<form>
  <label for="quantity">Quantity (between 1 and 5):</label>
  <input type="number" id="quantity" name="quantity" min="1" max="5">
</form>

Input Restrictions
Here is a list of some common input restrictions:

Attribute Description
_checked_: Specifies that an input field should be pre-selected when the page loads (for type="checkbox" or type="radio")
_disabled_ :Specifies that an input field should be disabled
_max_: Specifies the maximum value for an input field
_maxlength_ :Specifies the maximum number of character for an input field
_min_: Specifies the minimum value for an input field
_pattern_: Specifies a regular expression to check the input value against
_readonly_: Specifies that an input field is read only (cannot be changed)
_required_: Specifies that an input field is required (must be filled out)
_size_: Specifies the width (in characters) of an input field
_step_: Specifies the legal number intervals for an input field
_value_: Specifies the default value for an input field
You will learn more about input restrictions in the next chapter.

The following example displays a numeric input field, where you can enter a value from 0 to 100, in steps of 10. The default value is 30:

Example

<form>
  <label for="quantity">Quantity:</label>
  <input type="number" id="quantity" name="quantity" min="0" max="100" step="10" value="30">
</form>

17. Input Type Range
    The <input type="range"> defines a control for entering a number whose exact value is not important (like a slider control). Default range is 0 to 100. However, you can set restrictions on what numbers are accepted with the min, max, and step attributes:

Example

<form>
  <label for="vol">Volume (between 0 and 50):</label>
  <input type="range" id="vol" name="vol" min="0" max="50">
</form>

19. Input Type Search
    The <input type="search"> is used for search fields (a search field behaves like a regular text field).

Example

<form>
  <label for="gsearch">Search Google:</label>
  <input type="search" id="gsearch" name="gsearch">
</form>

20. Input Type Tel
    The <input type="tel"> is used for input fields that should contain a telephone number.

Example

<form>
  <label for="phone">Enter your phone number:</label>
  <input type="tel" id="phone" name="phone" pattern="[0-9]{3}-[0-9]{2}-[0-9]{3}">
</form>

21. Input Type Time
    The <input type="time"> allows the user to select a time (no time zone).

Depending on browser support, a time picker can show up in the input field.

Example

<form>
  <label for="appt">Select a time:</label>
  <input type="time" id="appt" name="appt">
</form>

22. Input Type Week
    The <input type="week"> allows the user to select a week and year.

Depending on browser support, a date picker can show up in the input field.

Example

<form>
  <label for="week">Select a week:</label>
  <input type="week" id="week" name="week">

## Let's Learn ABout Input Check and Radio

Understanding HTML Input: Checkbox and Radio Buttons

In forms, sometimes users need to select options — either one or many.
HTML provides two input types for this:

- ✅ Checkboxes — allow users to select multiple options.

- 🔘 Radio buttons — allow users to select only one option from a group.

✅ 1. Checkbox Input

The <input type="checkbox"> defines a checkbox.

Checkboxes let a user select ZERO or MORE options of a limited number of choices.

🔹 Syntax
<input type="checkbox" id="html" name="language" value="HTML">
<label for="html">HTML</label>

Example: Multiple Checkboxes

<h3>Select the languages you know:</h3>

<input type="checkbox" id="html" name="language" value="HTML">
<label for="html">HTML</label>

<input type="checkbox" id="css" name="language" value="CSS">
<label for="css">CSS</label>

<input type="checkbox" id="js" name="language" value="JavaScript">
<label for="js">JavaScript</label>

## 🟢 Explanation:

Each checkbox is independent.

Users can check any number of boxes.

The value is what gets sent to the server when the form is submitted.

🔹 Default Checked Checkbox
<input type="checkbox" id="html" name="language" value="HTML" checked>
<label for="html">HTML</label>

➡ The checked attribute makes it pre-selected.

## 🔘 2. Radio Input

The <input type="radio"> defines a radio button.

Radio buttons let a user select ONE of a limited number of choices.

🔹 Syntax
<input type="radio" id="male" name="gender" value="Male">
<label for="male">Male</label>

Example: Grouped Radio Buttons

<h3>Select your gender:</h3>

<input type="radio" id="male" name="gender" value="Male">
<label for="male">Male</label>

<input type="radio" id="female" name="gender" value="Female">
<label for="female">Female</label>

<input type="radio" id="other" name="gender" value="Other">
<label for="other">Other</label>

🟢 Explanation:

All radios share the same name → that’s how they form a group.

Only one option can be selected per group.

The value of the chosen radio is sent when submitting.

🔹 Default Selected Radio
<input type="radio" id="female" name="gender" value="Female" checked>
<label for="female">Female</label>

We can use some Example of Radio and Checkbox together

## ⚙️ 4. Using Checkbox & Radio Together

You can combine both in one form:

<form>
  <h3>Select your gender:</h3>
  <input type="radio" id="male" name="gender" value="Male">
  <label for="male">Male</label>

  <input type="radio" id="female" name="gender" value="Female">
  <label for="female">Female</label>

  <h3>Select your skills:</h3>
  <input type="checkbox" id="html" name="skills" value="HTML">
  <label for="html">HTML</label>

  <input type="checkbox" id="css" name="skills" value="CSS">
  <label for="css">CSS</label>

  <input type="checkbox" id="js" name="skills" value="JavaScript">
  <label for="js">JavaScript</label>
</form>

## Mistakes you need to avoid on Radio and Checkbox input

🧩 6. Common Mistakes

- Forgetting name in radio: Makes each button act separately -> Use same name for group

- Forgetting for in label: Reduces accessibility Always -> link label with id

## Input Restrictions

Here is a list of some common input restrictions:

- Attribute Description
- checked Specifies that an input field should be pre-selected when the page loads (for type="checkbox" or type="radio")
- disabled Specifies that an input field should be disabled
- max: Specifies the maximum value for an input field
- maxlength: Specifies the maximum number of character for an input field
- min: Specifies the minimum value for an input field
- pattern: Specifies a regular expression to check the input value against
- readonly: Specifies that an input field is read only (cannot be changed)
- required: Specifies that an input field is required (must be filled out)
- size: Specifies the width (in characters) of an input field
- step: Specifies the legal number intervals for an input - field
- value: Specifies the default value for an input field
