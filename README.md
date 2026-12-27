# Smart Notes Management System

A frontend for organizing course notes, built with HTML5 and CSS3 only. It is a university academic project that demonstrates page structure, form design, responsive layout and CSS-only interaction.

**Live site:** https://smart-notes-ms.netlify.app

> This is a frontend demonstration. It has no server and no database. Accounts are not checked, and notes, categories and profile changes are not saved. All names, notes and dates are sample content.

## Contents

1. [Objectives](#objectives)
2. [Technologies](#technologies)
3. [Pages](#pages)
4. [Folder structure](#folder-structure)
5. [Run the project](#run-the-project)
6. [How it works without JavaScript](#how-it-works-without-javascript)
7. [Development stages](#development-stages)
8. [Testing](#testing)
9. [Publish to GitHub](#publish-to-github)
10. [Deploy to Netlify](#deploy-to-netlify)
11. [Expected result](#expected-result)
12. [Limitations](#limitations)

## Objectives

- Build a complete and consistent interface for a notes management system.
- Place Login and Sign Up on one page and switch between them with CSS.
- Organize notes by category, date and favorite status.
- Create clear, accessible forms with built-in HTML validation.
- Support desktop computers, laptops, tablets and phones.

## Technologies

| Technology | Used for |
| --- | --- |
| HTML5 | Page structure, forms, validation and the mobile menu (`popover` attribute) |
| CSS3 | Layout (Grid and Flexbox), design, responsive rules, view switching and filters |

There is no JavaScript, framework, external font or other dependency.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Login and Sign Up forms on one page |
| `dashboard.html` | Summary cards, recent notes, activity, notes overview and categories |
| `notes.html` | All notes, filters, search results layout and empty results layout |
| `add-note.html` | Form for a new note |
| `edit-note.html` | Edit form for each sample note |
| `note-details.html` | Full text of each sample note and the delete confirmation |
| `categories.html` | Category table with add, view, edit and delete panels |
| `favorites.html` | Notes marked with a star |
| `profile.html` | Profile information and the Edit Profile form |

## Folder structure

```text
smart_notes_management_system/
├── index.html
├── dashboard.html
├── notes.html
├── add-note.html
├── edit-note.html
├── note-details.html
├── categories.html
├── favorites.html
├── profile.html
├── static/
│   └── css/
│       ├── style.css         Colors, typography, page layout, shared components
│       ├── auth.css          Login and Sign Up page
│       ├── dashboard.css     Dashboard
│       ├── notes.css         Note list, filters, favorites, note details
│       ├── forms.css         Fields and form layout
│       ├── categories.css    Categories page
│       ├── profile.css       Profile page
│       └── responsive.css    All media queries, loaded last
└── README.md
```

## Run the project

1. Download or clone the repository.
2. Open `index.html` in a browser.
3. Enter any username and password, then select **Login**.

Nothing needs to be installed. Use a current browser: Chrome or Edge 119 or later, Firefox 125 or later, or Safari 17 or later.

## How it works without JavaScript

**Login and Sign Up.** The two links change the end of the page address to `#signup` or `#login`. The browser marks the section with that id as `:target`, and CSS shows it and hides the other one. With no id in the address, Login is shown.

```css
#signup { display: none; }
#signup:target { display: block; }
#signup:target ~ #login { display: none; }
```

**Note details, edit forms and category panels.** These pages use the same idea. For example, `note-details.html#monthly-budget` shows only the "Monthly budget" note.

**Filters.** Each note has `data-category` and `data-month` attributes. The CSS `:has()` selector reads the selected option and hides every note that does not match. The three filters can be combined.

```css
.notes-browser:has([value="research"]:checked) .note-item:not([data-category="research"]) {
  display: none;
}
```

**Number of notes shown.** A CSS counter counts only visible notes, so the total below the list changes with the filters.

**Clear filters and Restore sample favorites.** Both are standard HTML reset buttons.

**Mobile menu.** The Menu button opens the sidebar with the HTML `popover` attribute. The Escape key and a tap outside the menu close it.

**Form fields without a `name` attribute.** This is deliberate. The browser still checks required fields, but it does not add typed values, such as a password, to the page address.

## Development stages

| Stage | What was done |
| --- | --- |
| 1. Project structure | Created the HTML files and the `static/css` folder. |
| 2. Login and Sign Up | Wrote both forms in `index.html` and switched them with `:target`. |
| 3. Design system | Stored the colors, spacing and sizes as CSS variables, then styled the shared buttons, panels and tables. |
| 4. Dashboard | Added the welcome message, summary cards, recent notes, activity and overview sections. |
| 5. Notes | Built the note list, search form and filters. |
| 6. Add and Edit Note | Created the note forms with labels and required fields. |
| 7. Note Details | Displayed the full note beside its category and dates. |
| 8. Categories | Built the category table and its side panel. |
| 9. Favorites | Listed starred notes and designed the empty state. |
| 10. Profile | Added the profile information and its edit form. |
| 11. Navigation | Used the same top bar and sidebar on every page and linked all pages. |
| 12. Responsive design | Adjusted the layout for small laptops, tablets and phones. |
| 13. Testing | Checked links, forms, filters, layout and code validity. |
| 14. GitHub | Prepared this README and the upload steps. |
| 15. Netlify | Prepared the deployment steps. |

## Testing

Use this list to test the project in a browser.

| Test | Expected result |
| --- | --- |
| Open `index.html` | The Login form is visible. |
| Select **Sign Up**, then **Login** | The form changes without opening another page. |
| Submit an empty Login form | The browser asks for the username. |
| Log in with any values | The dashboard opens and the address contains no password. |
| Open every sidebar link | Each page opens and its link is highlighted. |
| Choose a category, a date and **Favorites only** in All Notes | Only matching notes remain and the total changes. |
| Select **Clear filters** | All ten notes return. |
| Open **View**, **Edit** and **Delete** for a note | The selected note is shown each time. |
| Submit the Add Note and Edit Note forms | A message explains that nothing was saved. |
| Open **View**, **Edit** and **Delete** for a category | The side panel shows the selected category. |
| Clear all four stars in Favorites | The empty state appears. **Restore sample favorites** brings the notes back. |
| Make the window narrower than 900px | The sidebar becomes a menu and nothing scrolls sideways. |

To check the code, upload the files to the [W3C HTML validator](https://validator.w3.org/) and the [W3C CSS validator](https://jigsaw.w3.org/css-validator/).

## Publish to GitHub

**First upload**

1. On GitHub, create an empty repository named `SmarNote-MS`. Do not add a README there, because this project already has one.
2. Open a terminal in the `smart_notes_management_system` folder.
3. Run these commands.

```bash
git init
git add .
git commit -m "Add Smart Notes Management System frontend"
git branch -M main
git remote add origin https://github.com/saadaqm367-lang/SmarNote-MS.git
git push -u origin main
```

**Later changes**

```bash
git status
git add .
git commit -m "Describe the change"
git push
```

`git status` lists the changed files. `git add` selects them, `git commit` records them and `git push` sends them to GitHub.

## Deploy to Netlify

1. Sign in at [netlify.com](https://www.netlify.com/) with your GitHub account.
2. Choose to add a new project and import an existing project from GitHub.
3. Select `SmarNote-MS`.
4. Leave the build command empty and set the publish directory to `.` (a single dot).
5. Start the deployment. Netlify gives the site a public address that ends in `.netlify.app`.
6. Change the project name in the Netlify settings if you want a clearer address.
7. Open the address on a computer and on a phone, then repeat the tests above.

Netlify publishes the site again after every `git push`.

## Expected result

The finished site opens on the Login form. After login, the visitor can move between the dashboard, notes, categories, favorites and profile from the sidebar. Ten sample notes in seven categories can be filtered, opened, edited and marked as favorites in the interface. The same pages work on a phone, where the sidebar becomes a menu.

## Limitations

- Keyword search cannot run in HTML and CSS. The search form opens a fixed example of the results layout.
- The Sign Up form cannot compare the two passwords, because that needs a script or a server.
- A star changed on one page returns to its original state when the page is opened again.
- On the live site, Netlify adds its own "Powered by Netlify" badge, which uses a small script. It is part of the free hosting plan and not part of this project. The source code contains no JavaScript.
- To save real data, the project would need a backend and a database, which are outside its scope.
