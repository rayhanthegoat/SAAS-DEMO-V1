# FL Function School — Demo Website

A responsive React + TypeScript + Vite school website for FL Function School, Dhaka, Bangladesh.

## Run locally
1. Install Node.js 18+.
2. Extract this project and open a terminal in the project folder.
3. Run `npm install`.
4. Run `npm run dev` and open the local URL shown by Vite.
5. Run `npm run build` to create the production build in `dist/`.

## Demo portal credentials
| Role | User ID | Password |
|---|---|---|
| Student | `STU1001` | `student123` |
| Teacher | `TCH1001` | `teacher123` |
| Parent | `PAR1001` | `parent123` |
| Public | Choose Public on portal page | No password |

## Included
- Responsive homepage and public information routes
- Admission enquiry form with browser-local tracking ID
- Student, Teacher, Parent and Public demo role selection and dashboards
- Demo login/logout using localStorage
- Public notice board, events, contact form, SVG logo and favicon

## Important demo limitations
This is a front-end demonstration, not a production school management system. Authentication and demo application records use browser `localStorage`; credentials are visible in source code and are not secure. Dashboard tiles display sample data and do not write to a real database. Contact submissions are not emailed. Do not use real student or guardian information. Before production use, add a secure backend, database, server-side authentication, authorization, validation, file storage, audit logging, backups, HTTPS and privacy/security review.

## Sample content
All names, statistics, contact details, dates and school information are fictional placeholders for demonstration. Replace them with verified school information before publishing.

## Deploy
Push the project to GitHub. For Vercel/Netlify, use build command `npm run build` and output directory `dist`.
