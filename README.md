Dr S Gayathri's Growth Space

A single-page personal and academic workspace: habits, goals, notes, journal, academic desk, Assistant Gayathri chat, Canva and Excel studio, and a lesson plan and question paper Word generator.

Files
File	Purpose
index.html	The whole website (HTML, CSS and JavaScript in one file)
vercel.json	Vercel settings (clean URLs)
README.md	This guide
Deploy

Vercel (GitHub)

Create a new GitHub repository and upload these files.
On vercel.com choose Add New, Project, import the repository and click Deploy. Leave the settings as they are.

Vercel (command line)

Install Node.js, open this folder in a terminal and run npx vercel.
Press Enter at each question.

Netlify (easiest) Go to app.netlify.com/drop and drag this folder onto the page.

The main page must be named index.html.

Login

The page opens on a login screen. There are two modes.

Simple mode (default). Used while the Supabase details below are empty. The email and password are checked inside the page. This keeps casual visitors out but is not truly secure.
Supabase mode (recommended). Login is checked on the Supabase server.
Set up Supabase login
Create a project at supabase.com (use a separate project for this page).
Go to Authentication, Users, Add user. Enter your email and a password of at least 6 characters, and tick Auto confirm user.
Go to Authentication, Providers, Email and turn off Allow new users to sign up.
Go to Project Settings, API and copy the Project URL and the anon public key.
Open index.html, search for SUPA_URL near the end of the file and paste the two values:
js
var SUPA_URL="https://your-project.supabase.co";
var SUPA_KEY="your-anon-public-key";
Redeploy. Never paste the service_role key into this file.
Using the page
Sign in with your email and password. Log out is at the top right.
Habits, goals, notes and journal entries are saved in your own browser (local storage), so they stay on that device and browser only.
The assistant, Canva and Excel tools need an internet connection. Open the deployed site or the downloaded file in Chrome or Safari; some previews block outside connections.
Troubleshooting
Vercel deploy fails: make sure the file is named index.html and sits at the top level of the repository.
Login does nothing: open the file in Chrome or Safari, not inside a preview.
Supabase says wrong password: check the user exists and is confirmed, and that the password has at least 6 characters.
