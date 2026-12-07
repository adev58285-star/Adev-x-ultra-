🚀 ∆RY∆N X SESSIONS

ARYAN X WhatsApp Session Generator

A powerful WhatsApp Session Server supporting Pairing Code Login, QR Code Login, Short Session IDs, MongoDB and PostgreSQL storage.

Built and rebranded for the ARYAN X Bot Fleet.

---

🚀 ONE-CLICK HEROKU DEPLOYMENT

Deploy ARYAN X Pair Site Directly to Heroku

""Deploy" (https://www.herokucdn.com/deploy/button.svg)" (https://heroku.com/deploy?template=YOUR_GITHUB_REPOSITORY_URL)

Click the button above to deploy your own ARYAN X Pairing Server on Heroku.

---

✨ FEATURES

- Pairing Code Login
- QR Code Login
- Automatic Session Generation
- Short Session ID System
- MongoDB Support
- PostgreSQL Support
- Heroku Deployment
- Render Deployment
- Koyeb Deployment
- Session Storage
- Session Retrieval API
- Health Check Endpoint
- ARYAN X Branding

---

🆔 SESSION ID SYSTEM

All sessions use the ARYAN X prefix.

Example:

"ARYAN-X~a8k92p"

Default configuration:

SESSION_PREFIX=ARYAN-X~
SESSION_ID_LENGTH=6

---

🌐 AVAILABLE ENDPOINTS

Endpoint| Description
"/"| Home Page
"/pair"| Pairing Code Page
"/qr"| QR Login Page
"/code?number=2547xxxxxxx"| Generate Pairing Code
"/qr/session"| QR Session Page
"/session/:id"| Retrieve Session
"/health"| Server Health

---

🔑 ENVIRONMENT VARIABLES

Configure the following variables:

DATABASE_URL=YOUR_DATABASE_URL
SESSION_PREFIX=ARYAN-X~
SESSION_ID_LENGTH=6
GC_JID=
BOT_REPO=YOUR_GITHUB_REPOSITORY_URL
WA_CHANNEL=
MSG_FOOTER=> *∆RY∆N X SESSIONS*
DEBUG=false
INTAKE_URL=
INTAKE_KEY=
PORT=50900

"DATABASE_URL" is required. Use a valid MongoDB or PostgreSQL connection URL.

---

🚀 HEROKU DEPLOYMENT

1. Fork this repository.
2. Click the HEROKU DEPLOY BUTTON above.
3. Log in to your Heroku account.
4. Choose your app name.
5. Configure your environment variables.
6. Add your database connection URL.
7. Click Deploy App.
8. Wait for deployment to complete.
9. Open your application.

Your ARYAN X Pair Site will be ready.

---

🌍 RENDER DEPLOYMENT

1. Open Render.
2. Select New Web Service.
3. Connect your GitHub repository.
4. Select your repository.
5. Build Command:

npm install

6. Start Command:

npm start

7. Add your environment variables.
8. Click Deploy Web Service.

---

☁️ KOYEB DEPLOYMENT

1. Open Koyeb.
2. Create a new Web Service.
3. Connect GitHub.
4. Select your repository.
5. Choose Buildpack.
6. Set the Run Command:

npm start

7. Configure your environment variables.
8. Deploy your application.

---

💻 LOCAL INSTALLATION

git clone YOUR_GITHUB_REPOSITORY_URL
cd YOUR_REPOSITORY_NAME
npm install
npm start

---

🗄️ DATABASE SUPPORT

Supported databases:

- MongoDB Atlas
- PostgreSQL
- Neon Database
- Supabase PostgreSQL

A valid database connection is required for session storage.

---

📡 HEALTH CHECK

Check your server status using:

https://YOUR-APP-URL/health

---

👨‍💻 DEVELOPER

∆RY∆N X

WhatsApp Bot Developer

Project: ARYAN X SESSIONS

© 2026 ARYAN X. All Rights Reserved.
