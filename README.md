# Math test builder

A single-file tool for teachers who want to build, print, collect and grade math tests where **every student gets their own version** of each task.

It is one HTML file that runs in Chrome or Edge. There is nothing to install, no account and no server. Your questions, tests, classes and results are stored in your own browser.

> **Status: beta.** The interface is in English. The printed tests and student reports use Swedish labels and the grading model is built around the Swedish E/C/A scale (grades A–F).

## What it does

1. **Questions.** Build a pool of tasks from blocks: random integers and decimals, calculations, functions, symbolic expressions, conditions, angles, figures and so on. A task is a template, so each student gets different numbers and a matching answer key.
2. **Tests.** Combine tasks into tests with parts, a type (chapter test, diagnostic, practice test, retake, course test), area and date.
3. **Classes.** Keep students and the tests assigned to them. Each student gets a seed, so their version of the test can always be recreated.
4. **Assign and print.** Print or save a personal test for every student. Each page has a QR code that identifies test, class and student. Options include spreading the test over a set number of pages, writing areas (also sized by points), answer boxes, point labels, grade box and print presets that you can save and reuse.
5. **Scan.** Scan the written tests and the tool matches every page to the right student by its QR code and cuts out each task for grading.
6. **Results.** Grade task by task with points per ability level (E, C, A), see the scanned work next to the answer key, and set grade boundaries. Use **Question by question** with the **Only not assessed** filter to find tasks you missed, and **Only scanned students** to hide students who did not write the test.
7. **Overview and reports.** Compare tests across a class, merge retakes with the original test, see statistics, colour-coded points and grades, and create a PDF report per student. A student only sees a grade if you choose to show one (**Shown grade**).
8. **Answers.** Print answer keys with full worked solutions for the exact versions your students got.

## Grade boundaries

- Grade boundaries can be entered on the test as defaults.
- Each class inherits the defaults and can change them on the Results tab. A change there only applies to that assigned test and that class.
- Grades are shown in the results as a suggestion. What the student sees on the report is set separately, per student, as **none**, **Auto** (follows the boundaries), a grade A–F, or pass/fail.

## Getting started

1. Download the latest `math-test-builder-v0.1.x.html` file.
2. Open it in **Chrome or Edge**.
3. Create a few questions, build a test, add a class and assign the test.
4. Print, let the students write, scan the pages and grade.

## Your data

- Everything is stored in your browser (`localStorage`). Nothing is sent anywhere.
- Clearing the browser data removes your tests and classes. Use **Export questions, tests and classes** regularly, or choose folders for automatic backups. Saving to folders needs Chrome or Edge.
- The tool keeps its own recent backups and a print log, so a printed test can be recreated and scanned pages can be matched later.
- Student names are personal data. Treat exported files and backup folders accordingly.

## Versions

Every change gets a new version number and a new file, for example `math-test-builder-v0.1.193.html`, and the file is never overwritten. The version history is at the top of the HTML file, in a comment.

## Known limitations

- Beta software: keep backups and check printouts before handing them out.
- Printed labels and reports are in Swedish. The grading scale is the Swedish one.
- Scanning and saving to folders need a recent Chrome or Edge.
- Browser storage is per browser and per computer. Moving to another computer means exporting and importing.

## License

Add your license here.
