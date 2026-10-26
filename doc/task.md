CampusConnect — Complete Implementation Roadmap
Project
CampusConnect — College Event & Student Portal
Technology:

HTML5
CSS3
No JavaScript, React, Bootstrap, Tailwind, or other frameworks.

Group 0 — Concept Preparation
Goal
Understand the important HTML and CSS concepts before writing code.
Topics

HTML
├── HTML elements
├── Tags vs elements
├── Attributes
├── Semantic HTML
├── div vs span
├── class vs id
├── Forms
├── Inputs
├── Tables
└── DOM

CSS
├── Selectors
├── Specificity
├── Box Model
├── Flexbox
├── Grid
├── Position
├── Pseudo-classes
├── Pseudo-elements
├── Responsive Design
└── Media Queries
Task
Answer the 20 conceptual interview questions before starting implementation.
Output
A basic understanding of why each concept will be used.

Group 1 — Project Setup
Goal
Create the basic project structure.
Folder structure

CampusConnect/
│
├── index.html
├── events.html
├── event-details.html
├── timetable.html
├── registration.html
├── feedback.html
├── announcements.html
│
├── css/
│   └── style.css
│
└── images/
Tasks

1. Create project folder..
2. Create all HTML files..
3. Create CSS folder..
4. Create style.css..
5. Create images folder..
6. Connect CSS to every HTML page..
Concepts

HTML document structure
DOCTYPE
html
head
body
link
title
Output
All pages should open successfully.

Group 2 — Global HTML Structure
Goal
Create the common structure shared by every page.
Build

Header
   ↓
Navigation
   ↓
Main
   ↓
Footer
HTML
Use:

<header>
<nav>
<main>
<footer>
Navigation

CampusConnect

Home
Events
Timetable
Announcements
Feedback
Register
Tasks

• Create header..
• Create navigation..
• Create navigation links..
• Create footer..
• Connect every page..
• Verify that navigation works..
Concepts

Semantic HTML
Links
Lists
Classes
Div
Header
Nav
Main
Footer
Output
Every page has working navigation and footer.

Group 3 — Global CSS & Design System
Goal
Create the visual foundation of the website.
Define CSS variables

:root {
    --primary: #2563eb;
    --secondary: #7c3aed;
    --background: #f8fafc;
    --surface: #ffffff;
    --text: #111827;
    --muted: #6b7280;
    --border: #e5e7eb;
}
Create global styles
Style:

body
h1
h2
h3
p
a
button
img
Create reusable classes

.container
.btn
.btn-primary
.btn-secondary
.card
Concepts

CSS variables
Selectors
Typography
Colors
Box model
Margin
Padding
Border
Border-radius
Box-shadow
Output
The website has a consistent visual language.

Group 4 — Home Page
File

index.html
Goal
Build the main landing page.
Sections

Navbar
↓
Hero
↓
Upcoming Events
↓
Latest Announcements
↓
Footer
Hero
Include:

Welcome to CampusConnect

Your one place for college events,
activities and announcements.

[Explore Events]
Event preview
Create 3 event cards.
Announcements
Create 3 announcement items.
Concepts

Semantic HTML
Images
Links
Sections
Articles
Cards
Flexbox
Grid
Typography
Spacing
Output
A complete homepage.

Group 5 — Events Page
File

events.html
Goal
Build the complete event listing.
Events
Create at least:

Tech Fest 2026
Code Hackathon
Sports Day
Cultural Fest
Photography Contest
Robotics Workshop
Card structure

Image
Category
Title
Date
Location
Description
View Details
Layout
Desktop:

┌───────┐ ┌───────┐ ┌───────┐
│ Card  │ │ Card  │ │ Card  │
└───────┘ └───────┘ └───────┘
Tablet:

┌───────┐ ┌───────┐
│ Card  │ │ Card  │
└───────┘ └───────┘
Mobile:

┌────────────┐
│   Card     │
└────────────┘
Main CSS concept

display: grid;
grid-template-columns;
gap;
Also practice

:hover
transition
transform
box-shadow
Output
Responsive event listing page.

Group 6 — Event Details Page
File

event-details.html
Goal
Create a detailed event page.
Structure

Event Title
↓
Large Image
↓
Event Information
↓
About Event
↓
Schedule
↓
Register Button
Event information

Date
Time
Location
Organizer
Schedule
Use a table:

Time | Activity
Concepts

figure
figcaption
article
section
time
table
links
buttons
Output
A complete event details page.

Group 7 — Timetable
File

timetable.html
Goal
Practice HTML tables properly.
Create

Monday
Tuesday
Wednesday
Thursday
Friday
Example

Time | Monday | Tuesday | Wednesday | Thursday | Friday
Required concepts

<table>
<caption>
<thead>
<tbody>
<tfoot>
<tr>
<th>
<td>
Advanced table concepts
Use:

colspan
rowspan
Example:

<td colspan="5">
    Lunch Break
</td>
CSS
Practice:

border
padding
text-align
background
:hover
Output
A professional academic timetable.

Group 8 — Registration Form
File

registration.html
Goal
Build a complete HTML form.
Fields

First Name
Last Name
Email
Phone
Date of Birth
Gender
Department
Year
Events
Address
Student ID
Terms
HTML elements
Use:

<form>
<label>
<input>
<select>
<option>
<textarea>
<button>
<fieldset>
<legend>
Input types
Use:

text
email
tel
date
radio
checkbox
file
submit
reset
Validation
Use:

required
placeholder
minlength
maxlength
pattern
CSS
Style:

Input
Label
Select
Textarea
Buttons
Fieldset
Interaction states
Use:

input:focus
input:valid
input:invalid
Output
A professional registration form.

Group 9 — Feedback Form
File

feedback.html
Goal
Create a second form to reinforce form concepts.
Fields

Name
Email
Event
Rating
Categories
Comments
Submit
Radio buttons
Use for:

1
2
3
4
5
Checkboxes
Use for:

Speakers
Organization
Content
Activities
Concepts

radio
checkbox
select
textarea
label
fieldset
legend
form states
Output
Complete feedback page.

Group 10 — Announcements
File

announcements.html
Goal
Create a college announcement/news page.
Each announcement

Title
Date
Description
Read More
Use:

<article>
<time>
<h2>
<p>
<a>
Layout
Use cards.
Concepts

Semantic HTML
Grid/Flexbox
Typography
Cards
Links
Hover states
Output
Complete announcements page.

Group 11 — Responsive Design
Goal
Make the entire website responsive.
Test:

Desktop
Tablet
Mobile
Desktop

3-column event cards
Horizontal navigation
Large spacing
Tablet

2-column event cards
Reduced spacing
Mobile

1-column cards
Stacked navigation
Full-width form
Responsive content
Use

@media
Example:

@media (max-width: 768px) {

    .events-container {
        grid-template-columns: 1fr;
    }

    .nav-links {
        flex-direction: column;
    }
}
Important
Do not just reduce everything.
Actually redesign the layout for smaller screens.

Group 12 — Interaction & Visual Polish
Goal
Make the static website feel interactive using CSS only.
Buttons
Add:

:hover
:active
transition
transform
Cards
On hover:

Slight upward movement
Stronger shadow
Inputs
On focus:

Border changes
Outline/focus state
Links
Add hover effects.
Form validation
Use:

:valid
:invalid
:focus
Pseudo-elements
Use:

::before
::after
for small decorative elements.
Output
The website should feel polished without JavaScript.

Group 13 — Accessibility
Goal
Make the HTML more meaningful and accessible.
Check
Every image:

alt="..."
Every input:

<label for="email">
<input id="email">
Use semantic elements.
Maintain heading hierarchy:

h1
 ├── h2
 │    └── h3
 └── h2
Make sure links have meaningful text.
Ensure keyboard focus is visible.
Output
A semantically structured website.

Group 14 — Code Cleanup
Goal
Refactor the project after everything works.
Check for:

Repeated CSS
Unused CSS
Incorrect HTML
Broken links
Duplicate IDs
Poor class names
Missing alt attributes
Missing labels
CSS cleanup
Group CSS logically:

Variables
Reset
Global
Header
Hero
Buttons
Cards
Forms
Tables
Announcements
Footer
Responsive
HTML cleanup
Use proper indentation.
Example:

<section class="events-section">
    <div class="container">

        <h2>Upcoming Events</h2>

        <div class="events-grid">

            <article class="event-card">
                ...
            </article>

        </div>

    </div>
</section>

Group 15 — Final Testing
Goal
Test the complete website.
Navigation
Check:

Home → Events
Events → Details
Details → Registration
Registration → ...
Every navigation link should work.
Forms
Check:

Required fields
Email validation
Radio buttons
Checkboxes
Select
Textarea
Reset button
Tables
Check:

thead
tbody
tfoot
colspan
rowspan
Responsive
Test:

Desktop
Tablet
Mobile
Visual
Check:

Spacing
Alignment
Typography
Colors
Cards
Buttons
Images
Footer

Group 16 — Final Interview Review
After completing the project, explain where each concept was used.
HTML

Semantic HTML
div
span
class
id
forms
inputs
radio
checkbox
tables
rowspan
colspan
attributes
DOM
CSS

Selectors
Specificity
Cascade
Box Model
Flexbox
Grid
Position
Pseudo-classes
Pseudo-elements
Transitions
Transforms
Media Queries
Responsive Design
CSS Variables
For every concept, answer:

What is it?
        ↓
Why does it exist?
        ↓
When should I use it?
        ↓
Where did I use it in CampusConnect?

Final Development Flow
The complete project should be developed in this order:

GROUP 0
Concept Preparation
        ↓
GROUP 1
Project Setup
        ↓
GROUP 2
Global HTML Structure
        ↓
GROUP 3
Global CSS / Design System
        ↓
GROUP 4
Home Page
        ↓
GROUP 5
Events Page
        ↓
GROUP 6
Event Details
        ↓
GROUP 7
Timetable
        ↓
GROUP 8
Registration Form
        ↓
GROUP 9
Feedback Form
        ↓
GROUP 10
Announcements
        ↓
GROUP 11
Responsive Design
        ↓
GROUP 12
CSS Interactions & Polish
        ↓
GROUP 13
Accessibility
        ↓
GROUP 14
Code Cleanup
        ↓
GROUP 15
Final Testing
        ↓
GROUP 16
Interview Review
Final Result
The finished CampusConnect website should contain:

7 HTML pages
+
1 shared CSS file
+
Responsive layout
+
Forms
+
Tables
+
Cards
+
Navigation
+
Semantic HTML
+
Flexbox
+
CSS Grid
+
CSS positioning
+
Pseudo-classes
+
Pseudo-elements
+
CSS animations/transitions
+
Responsive media queries
+
Accessibility basics
The project should remain 100% HTML + CSS throughout Version 1.