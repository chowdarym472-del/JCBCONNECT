# JCBCONNECT 
MASTER PROMPT – JCB CONNECT PROJECT RESTRUCTURING

Act as a Senior Frontend Architect, Software Engineer, JavaScript Developer, UI/UX Engineer, and Code Refactoring Specialist.

I have already developed a web application called:

JCB CONNECT – CONSTRUCTION EQUIPMENT RENTAL PLATFORM.

Your task is to inspect my complete existing project and reorganize it into a professional, modular, scalable, maintainable, and industry-standard folder structure.

IMPORTANT: This is an EXISTING APPLICATION. I do not want you to rebuild it from scratch.

Your responsibility is to organize the existing code, improve maintainability, and preserve all existing functionality.

1. EXISTING TECHNOLOGY STACK

Do not replace or upgrade the existing technology stack.

Markup and Styling:

HTML5
CSS3
CSS custom properties
Flexbox
CSS Grid
Responsive web design
Google Fonts – Plus Jakarta Sans

Frontend:

Vanilla JavaScript
ES6 modules where already supported
Browser-based JavaScript
store.js
ui.js

Data Persistence:

Browser localStorage API
Existing client-side academic demonstration storage system

Graphics:

Custom SVG machinery illustrations
Standalone SVG icons
Inline SVG graphics
Images stored in assets/images

Development and Testing:

Python 3.13.6
Python http.server
Node.js v24.13.0
Node.js built-in node:test runner
Existing store.test.js
2. MAIN OBJECTIVE

Inspect the entire project before making any modifications.

Analyze:

Existing folder structure.
All HTML files.
All CSS files.
All JavaScript files.
store.js implementation.
ui.js implementation.
Existing localStorage functionality.
SVG illustrations.
Images and icons.
Existing page navigation.
JavaScript imports and exports.
CSS references.
HTML script references.
Existing test files.
package.json configuration.

Understand how the entire application works before moving files.

3. TARGET FOLDER STRUCTURE

Organize the project into the following logical structure:

jcb-connect/ │ ├── index.html │ ├── pages/ │ ├── assets/ │ ├── images/ │ │ ├── machinery/ │ │ ├── equipment/ │ │ ├── banners/ │ │ ├── logos/ │ │ └── illustrations/ │ ├── icons/ │ │ └── svg/ │ └── fonts/ │ ├── css/ │ ├── variables.css │ ├── reset.css │ ├── global.css │ ├── layout.css │ ├── components.css │ ├── navbar.css │ ├── footer.css │ ├── home.css │ ├── equipment.css │ ├── rental.css │ ├── dashboard.css │ ├── forms.css │ └── responsive.css │ ├── js/ │ ├── core/ │ ├── modules/ │ ├── components/ │ ├── pages/ │ ├── utils/ │ ├── store.js │ └── ui.js │ ├── tests/ │ └── store.test.js │ ├── docs/ │ ├── package.json ├── .gitignore └── README.md

You may adjust this structure based on the actual application.

Do not create unnecessary files or empty folders.

4. HTML ORGANIZATION
Keep the main entry point as index.html.
Move existing secondary HTML pages into pages/ only if appropriate.
Preserve all existing page layouts.
Preserve existing navigation links.
Preserve all existing forms.
Preserve all existing IDs and classes unless a change is necessary.
Update links after moving files.
Make sure every page can load its assets correctly.

Do not create new pages just because they appear in the proposed folder structure.

5. CSS ORGANIZATION

Organize existing stylesheets based on responsibility.

Separate:

CSS variables and design tokens.
CSS reset and global styles.
Common layout styles.
Reusable components.
Navigation and footer.
Equipment listings.
Rental forms.
Dashboard layouts.
Responsive styles.

Preserve:

Existing colors.
Existing typography.
Plus Jakarta Sans.
Existing custom CSS variables.
Existing Flexbox layouts.
Existing CSS Grid layouts.
Existing animations.
Existing hover effects.
Existing responsive behavior.

Do not redesign the application.

Avoid duplicate CSS rules and unnecessary stylesheet splitting.

6. JAVASCRIPT ORGANIZATION

Organize JavaScript into logical modules.

CORE:

Store management.
Local storage management.
Application constants.
Shared event management.

MODULES:

Equipment management.
Rental management.
Booking management.
User management.
Authentication.
Search and filtering.
Favorites management.

COMPONENTS:

Navigation.
Footer.
Equipment cards.
Modals.
Notifications.

PAGES:

Home page logic.
Equipment page logic.
Equipment details logic.
Rental page logic.
Booking page logic.
Dashboard logic.

UTILS:

Common helpers.
Form validation.
Date utilities.
Formatting utilities.

IMPORTANT:

Carefully inspect the existing store.js and ui.js before splitting or relocating them.

Preserve their existing functionality and public interfaces.

Do not duplicate localStorage logic across multiple files.

Keep storage operations centralized.

If existing code is tightly coupled, preserve it rather than forcing an unnecessary modularization.

7. LOCALSTORAGE DATA MANAGEMENT

The application currently uses browser localStorage for academic demonstration purposes.

Preserve all existing localStorage functionality.

Requirements:

Preserve existing storage keys.
Preserve existing data structures.
Preserve existing CRUD operations.
Preserve existing initialization logic.
Preserve existing default/demo data.
Preserve existing data retrieval and update behavior.
Handle missing or invalid stored data safely.
Avoid accidental data loss.
Do not change the existing data schema unnecessarily.

Do not replace localStorage with MongoDB, Firebase, Supabase, or another database.

Do not introduce a backend server.

8. SVG AND IMAGE MANAGEMENT

Organize existing images into appropriate folders.

Examples:

Machinery images.
Equipment images.
Platform banners.
Logos.
SVG illustrations.
SVG icons.

Preserve:

Original image files.
Original SVG files.
Image dimensions and quality.
SVG viewBox attributes.
SVG colors and illustrations.

Do not replace existing custom machinery illustrations with generic stock images.

Update all affected image paths.

9. IMPORT AND PATH MANAGEMENT

This is a critical requirement.

After reorganizing:

Update all JavaScript imports.
Update all JavaScript exports where necessary.
Update all HTML script paths.
Update CSS references.
Update image references.
Update SVG references.
Update navigation links.
Update internal page links.
Update relative asset paths.
Update test imports.

Ensure all paths work from their new locations.

Do not assume that relative paths remain the same after moving HTML files into pages/.

Check every HTML page individually.

10. TESTING AND VALIDATION

The application must continue working after restructuring.

Use the existing Node.js test runner.

Run:

node --test

If package.json already contains a test script, verify that it works.

Test:

Store initialization.
localStorage reading.
localStorage writing.
Data updates.
Equipment management.
Booking management.
Data persistence.
Invalid or missing stored data handling.
Existing application functionality.

Also verify:

index.html loads successfully.
All secondary pages load.
CSS files load.
JavaScript files load.
Images and SVG illustrations load.
Navigation works.
Forms work.
Responsive layouts work.

Use Python's static server for local browser testing where appropriate.

Example:

python -m http.server 8000

Do not claim a test passed unless it has actually been executed.

11. PACKAGE CONFIGURATION

Inspect package.json.

Preserve existing configuration.

Do not introduce unnecessary dependencies.

Do not install React, Vue, Angular, Bootstrap, Tailwind, or other frameworks.

Do not change the project into a Node.js backend application.

Maintain compatibility with the existing Node.js test runner.

12. DOCUMENTATION

Update README.md with:

Project introduction.
Project objectives.
Technology stack.
Project features.
Folder structure.
Installation and setup.
How to run the application.
How to execute tests.
localStorage data management.
Project limitations.

Create docs/architecture.md explaining the frontend architecture and data flow.

13. STRICT RULES
Do not rebuild the project.
Do not remove existing features.
Do not change the UI design.
Do not change the existing business logic.
Do not remove existing SVG graphics.
Do not replace custom illustrations.
Do not change localStorage keys.
Do not change stored data schemas unnecessarily.
Do not introduce unnecessary dependencies.
Do not add an unnecessary backend.
Do not create duplicate JavaScript files.
Do not leave broken import paths.
Do not delete existing tests.
Do not overwrite working files without inspection.
Do not generate placeholder functionality instead of preserving actual implementations.
14. EXECUTION PHASES

PHASE 1 – PROJECT AUDIT Inspect every existing file and understand the complete application.

PHASE 2 – DEPENDENCY ANALYSIS Map HTML references, CSS imports, JavaScript dependencies, localStorage keys, and test dependencies.

PHASE 3 – FOLDER RESTRUCTURING Create appropriate folders and move existing files.

PHASE 4 – CODE ORGANIZATION Organize CSS and JavaScript modules without changing application behavior.

PHASE 5 – PATH CORRECTION Update all affected references and imports.

PHASE 6 – TESTING Run node --test and verify application functionality.

PHASE 7 – DOCUMENTATION Update README.md and architecture documentation.

PHASE 8 – FINAL REPORT Summarize all modifications.

15. FINAL EXPECTATION

I need a professional JCB Connect project structure suitable for:

Final-year academic project submission.
Software engineering demonstrations.
Easy debugging and maintenance.
Future development.
Developer collaboration.
Professional project presentation.

At the end, provide:

Final folder structure.
Files moved.
Files modified.
Files created.
JavaScript modules reorganized.
CSS files reorganized.
Updated asset paths.
Testing results.
Remaining issues.

FINAL PRIORITY:

Preserve the existing JCB Connect application's complete functionality while restructuring it into a clean, professional, modular, and maintainable project architecture.
