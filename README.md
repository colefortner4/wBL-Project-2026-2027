# wBL-Project-2026-2027
# WBL-Project-2026-2027: Restaurant Shift & Task Tracker

## Development Stage 1
* **Target:** Build the core HTML structure (`index.html`) for the Restaurant Shift & Task Tracker.
* **Why I chose it:** Before adding styling or interactive checkboxes, the project needed a clean page structure to organize daily shift responsibilities.
* **Tasks:**
  * [x] Set up the initial `index.html` file structure
  * [x] Add opening shift checklist items
  * [x] Organize the page into separate Opening and Closing sections
  * [ ] Add interactive checkboxes and CSS styling in Stage 2

## Development Progress 1
* **Accomplished:** Created and committed `index.html` with structured headings and task lists for restaurant opening and closing shifts.
* **What went well:** Setting up the HTML file structure and committing updates directly in GitHub worked smoothly without errors.
* **Challenges:** Deciding how to keep the layout simple and easy to scan quickly during a fast-paced shift took some thought.
* **Next step:** Add CSS styling (`style.css`) and interactive checkboxes so staff can check off tasks as they finish them.

## Problem-Solving Log 1
* **Problem/Decision:** At first, all shift tasks were grouped into a single unorganized list, which made it hard to tell opening duties apart from closing duties.
* **What I tried:** I tested splitting the single list into two dedicated sections with `<h2>` subheadings (`Opening Tasks` and `Closing Tasks`).
* **Result:** The checklist became much easier to read at a glance and separated shift responsibilities clearly.
* **What I learned:** Organizing content logically in HTML first makes future styling and interactive features much easier to build.

## Development Revision 1
* **Change made:** Updated `index.html` to split the single task list into separate Opening and Closing sections and clarified the POS and prep steps.
* **Why I made it:** A single combined list would confuse staff working different shifts.
* **Result afterward:** The project now mirrors real-world restaurant shift workflows and gives a stronger foundation for Stage 2.

## Project Task List & Milestones
* [x] Create `wBL-Project-2026-2027` repository and invite `srachal674`
* [x] Complete Development Stage 1 (Core HTML structure & shift lists)
* [ ] Complete Development Stage 2 (Add CSS styling and interactive checkboxes)
## Learning Need 1
* **Need:** Learn how to add a simple JavaScript reset button so staff can clear all checked shift boxes at once instead of unchecking each box one by one.
* **Resource used:** MDN Web Docs (`querySelectorAll` and `addEventListener` guides) and W3Schools HTML/JavaScript checkbox examples.
* **What I learned:** Using `document.querySelectorAll('input[type="checkbox"]')` lets me select every checkbox on the page and loop through them to set `checkbox.checked = false` when a button is clicked.
* **How I tried it in the project:** Added a "Reset Checklist" button in `index.html` with a short `<script>` block that unchecks all boxes when clicked.
* **What happened:** Clicking the button cleared all checked boxes immediately during testing, though I noticed checked states still reset if the browser tab is refreshed.
* **Help question (if needed):** If I want checked boxes to stay saved even after a page refresh, is `localStorage` the simplest way to do that in plain HTML/JS?
* **Progress made:** The checklist now supports quick resetting between shifts in addition to checking off opening and closing tasks.
* **Next learning need:** Learn how to use `localStorage` to save checked shift items across page reloads.

## Updated Project Tasks (Module 7)
* [x] Add interactive checkboxes to opening and closing tasks
* [x] Add basic CSS styling for readability
* [x] Add a button to reset/clear checked boxes
* [ ] Save checked task states with `localStorage` and expand shift checklist items
