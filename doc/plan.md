CampusConnect — College Event & Student Portal
Project Goal
Build a static, responsive college event portal using only HTML5 and CSS3.
The purpose is to practice the most important HTML and CSS concepts used in interviews while building a realistic multi-page website.
Do not use JavaScript, React, Bootstrap, Tailwind, or any CSS framework.

1. Website Concept
CampusConnect is a college portal where students can:

• Discover upcoming college events.
• View event details.
• View their weekly timetable.
• Register for events.
• Submit event feedback.
• Read college announcements.
The website is static. Forms do not need a backend.

2. Pages
Create these 7 pages:

CampusConnect/
│
├── index.html              → Home
├── events.html             → All Events
├── event-details.html      → Event Details
├── timetable.html          → College Timetable
├── registration.html       → Event Registration
├── feedback.html           → Event Feedback
├── announcements.html      → Announcements
│
├── css/
│   └── style.css
│
└── images/

3. Page Requirements
Home — index.html
Include:

• Header/navigation.
• Hero section.
• Welcome message.
• CTA button.
• Upcoming events.
• 3 event cards.
• Latest announcements.
• Footer.
Structure:

Navbar
   ↓
Hero
   ↓
Upcoming Events
   ↓
Latest Announcements
   ↓
Footer

Events — events.html
Display at least 6 event cards.
Example events:

Tech Fest 2026
Code Hackathon
Sports Day
Cultural Fest
Photography Contest
Robotics Workshop
Each card should contain:

• Event image.
• Category.
• Event name.
• Date.
• Location.
• Short description.
• View Details link.
Use CSS Grid for the cards.

Event Details — event-details.html
Show detailed information about one event.
Include:

• Event image.
• Event name.
• Date.
• Time.
• Location.
• Organizer.
• Description.
• Event schedule.
• Register button.
Use a small HTML table for the event schedule.

Timetable — timetable.html
Create a weekly college timetable.
Use:

<table>
<thead>
<tbody>
<tfoot>
<tr>
<th>
<td>
Also demonstrate:

colspan
rowspan
Example:

Time | Monday | Tuesday | Wednesday | Thursday | Friday
Include a lunch break spanning multiple columns.

Registration — registration.html
Create a complete student event registration form.
Include:

First Name
Last Name
Email
Phone
Date of Birth
Gender
Department
Year
Event Selection
Address
Student ID Upload
Terms & Conditions
Register
Reset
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
Use HTML validation attributes such as:

required
placeholder
minlength
maxlength
pattern

Feedback — feedback.html
Create an event feedback form.
Include:

• Name.
• Email.
• Event selection.
• Rating using radio buttons.
• Feedback categories using checkboxes.
• Comments textarea.
• Submit button.

Announcements — announcements.html
Display at least 4 announcements.
Each announcement should contain:

• Title.
• Date.
• Description.
• Read More link.
Use semantic <article> elements.

4. Common Layout
Every page should have:

┌──────────────────────────────────────────┐
│ Logo | Home | Events | Timetable | ...  │
├──────────────────────────────────────────┤
│                                          │
│              PAGE CONTENT                │
│                                          │
├──────────────────────────────────────────┤
│ Footer | Links | Contact | Social        │
└──────────────────────────────────────────┘
Use semantic HTML:

<header>
<nav>
<main>
<section>
<article>
<footer>

5. Design Direction
The website should look:

• Modern.
• Clean.
• Professional.
• Student-friendly.
• Spacious.
• Responsive.
Use a white/light background with blue as the primary color and a secondary purple accent.
Use:

• Rounded cards.
• Soft shadows.
• Consistent spacing.
• Clear typography.
• Modern buttons.
• Subtle hover animations.
Do not make the design overly complicated.

6. CSS Requirements
The project must demonstrate these CSS concepts:
Selectors

element
.class
#id
descendant
child
Box Model

margin
padding
border
content
Layout

display
block
inline
inline-block
flex
grid
Flexbox
Use for:

• Navbar.
• Button groups.
• Small layouts.
Practice:

justify-content
align-items
gap
flex-direction
flex-wrap
Grid
Use for:

• Event cards.
• Form layouts where appropriate.
Practice:

grid-template-columns
grid-template-rows
gap
Positioning
Demonstrate:

relative
absolute
sticky
Pseudo-classes
Use:

:hover
:focus
:active
:checked
:valid
:invalid
Pseudo-elements
Use:

::before
::after
Other CSS
Practice:

box-shadow
border-radius
transition
transform
CSS variables

7. Responsive Design
The website must work on:

Desktop
Tablet
Mobile
Desktop:

3 event cards per row
Horizontal navigation
Tablet:

2 event cards per row
Mobile:

1 event card per row
Stacked navigation
Full-width forms
Responsive timetable
Use CSS media queries:

@media (max-width: 768px) {
    /* mobile styles */
}

8. HTML Concepts to Practice
The project should intentionally use:

HTML document structure
Semantic HTML
Headings
Paragraphs
Links
Images
Lists
Div
Span
Tables
Forms
Labels
Inputs
Radio buttons
Checkboxes
Select
Textarea
Buttons
Fieldset
Legend
HTML validation
Attributes
Classes
IDs

9. CSS Concepts to Practice
The project should intentionally use:

Selectors
Specificity
Cascade
Box Model
Colors
Typography
Spacing
Flexbox
Grid
Positioning
Pseudo-classes
Pseudo-elements
Transitions
Transforms
Shadows
CSS variables
Media queries
Responsive design

10. Important Rules
Rule 1
Use only:

HTML5
CSS3
Rule 2
Do not use:

JavaScript
React
Bootstrap
Tailwind
jQuery
CSS frameworks
Rule 3
Do not copy a complete template.
Build the website yourself.
Rule 4
Every major HTML/CSS concept should have a reason for being used.
For example:

Table
→ Timetable

Grid
→ Event cards

Flexbox
→ Navigation

Form
→ Registration

Radio buttons
→ Gender/Rating

Checkboxes
→ Multiple event preferences

Media query
→ Mobile layout

:hover
→ Card/button interaction

11. Final Expected Website
The final website should feel like a real college portal:

                  CampusConnect
                       │
        ┌──────────────┼──────────────┐
        │              │              │
       Home          Events        Timetable
        │              │              │
        │         Event Details        │
        │                             │
        ├──────── Registration ───────┤
        │                             │
        ├──────── Feedback ───────────┤
        │                             │
        └────── Announcements ────────┘
The final result should be responsive, visually consistent, and built from scratch using HTML and CSS.
Primary Learning Objective
Do not focus only on making the website look good.
The main objective is to understand:

Why each HTML element and CSS concept is being used, where it is appropriate, and how it contributes to the final website.