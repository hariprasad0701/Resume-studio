# Resume Studio

A browser-based toolkit for students: build a resume, check it, and find where to apply.

**Live demo:** https://hariprasad0701.github.io/Resume-studio/

## Features

- **Resume builder** with 20 original templates (single column, left and right sidebar, timeline), live preview, template preview window, student or experienced mode, sample resume, and Save as PDF.
- **Resume analyser** with 15+ ATS-style checks (contact details, sections, action verbs, measurable results, length, CGPA for students), a job-description keyword match, and upload support for PDF, DOCX, PPTX, ODT, RTF, TXT, MD and HTML.
- **Job finder** with a searchable India location list and live-search links to 9 job portals, plus a requirements guide for common roles.
- **Student hub** with a placement checklist and an application tracker.
- **Login, sign up and password reset** (demo only, see limitations).

## Tech

HTML, CSS and vanilla JavaScript in a single file. Uses JSZip and PDF.js (loaded from cdnjs) to read uploaded files in the browser. No backend and no build step.

## Run it

Open `index.html` in any modern browser. To host it, enable GitHub Pages for this repository.

## Limitations

- Accounts are stored in the browser's local storage, so this is a demo and not real authentication.
- The job finder opens live searches on each portal. It does not list jobs itself.
- Scanned (image-only) resumes cannot be read.
- The optional AI job match and AI feedback work only inside Claude's artifact viewer. Elsewhere the page falls back to keyword matching.

## Author

HARI PRASAD, KONGU ARTS AND SCIENCE COLLEGE
