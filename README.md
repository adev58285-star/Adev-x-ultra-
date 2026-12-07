∆RY∆N X SESSIONS

WhatsApp Session Server for the ARYAN X Bot Fleet — Pairing Code + QR Login, Short Session IDs, MongoDB or PostgreSQL Storage.

«Developed and rebranded for ARYAN X. Supports secure WhatsApp pairing and session delivery.»

✨ Features

- WhatsApp Pairing Code Login
- QR Code Login
- Short Session ID Generation
- MongoDB & PostgreSQL Support
- Heroku Deployment Support
- Automatic Session Storage
- Session Retrieval API
- Health Check Endpoint
- ARYAN X Branding

🌐 Endpoints

Route| Description
"GET /"| Home Page
"GET /pair"| Pairing Code Login
"GET /qr"| QR Code Login
"GET /code?number=2547xxxxxxx"| Generate Pairing Code
"GET /qr/session"| QR Session Page
"GET /session/:id"| Fetch Stored Session
"GET /health"| Server Health Check

🔑 Environment Variables

Variable| Default
"DATABASE_URL"| Required
"SESSION_PREFIX"| "ARYAN-X~"
"SESSION_ID_LENGTH"| "6"
"GC_JID"| Optional
"BOT_REPO"| Your Repository
"WA_CHANNEL"| ARYAN X Channel
"MSG_FOOTER"| "> *∆RY∆N X SESSIONS*"
"DEBUG"| "false"
"INTAKE_URL"| Optional
"INTAKE_KEY"| Optional
"PORT"| "50900"

🚀 DEPLOYMENT

1. HEROKU DEPLOYMENT

Deploy your ARYAN X SESSION ID SERVER to Heroku.

Step 1: Fork this repository to your GitHub account.

Step 2: Open Heroku and create a new app.

Step 3: Connect your GitHub repository.

Step 4: Add the following Config Vars:

SESSION_PREFIX=ARYAN-X~
SESSION_ID_LENGTH=6
DATABASE_URL=YOUR_DATABASE_CONNECTION_URL
DEBUG=false

Step 5: Configure deployment:

- Build Command: "npm install"
- Start Command: "npm start"
- Branch: "main"

Step 6: Click Deploy Branch.

Your ARYAN X Session Server will be deployed on Heroku.

2. RENDER DEPLOYMENT

1. Open Render.
2. Select New Web Service.
3. Connect your GitHub repository.
4. Build Command: "npm install"
5. Start Command: "npm start"
6. Add your Environment Variables.
7. Deploy your service.

3. KOYEB DEPLOYMENT

1. Open Koyeb.
2. Create a new Web Service.
3. Connect GitHub.
4. Select Buildpack.
5. Set Run Command to "npm start".
6. Configure Environment Variables.
7. Deploy.

🆔 SESSION ID FORMAT

All generated session IDs use the ARYAN X prefix.

Example:

ARYAN-X~a8k92p

Session IDs are generated using the configured prefix and random characters.

🗄️ DATABASE SUPPORT

Supported databases:

- MongoDB Atlas
- PostgreSQL
- Neon Database
- Supabase PostgreSQL

A valid "DATABASE_URL" is required.

💻 LOCAL INSTALLATION

git clone YOUR_REPOSITORY_URL
cd YOUR_REPOSITORY_NAME
npm install
npm start

❤️ DEVELOPER

∆RY∆N X

WhatsApp Bot Developer

Official Project: ARYAN X SESSIONS

© 2026 ARYAN X — All Rights Reserved.
