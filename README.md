# NxtWave Marketing Automation – Task 3 Helper Files

This small template is for **Task 3: Make Tool Integration** from the *Marketing Automations Specialist* assignment.

## Files

- `index.html` – A very simple lead capture form (Name + Email).
- `README.md` – This file, with instructions.

---

## How to Use This With Make (Integromat)

### 1. Create a Make Scenario

1. Log in to [make.com](https://www.make.com/).
2. Click **Create a new scenario**.
3. Add the first module as **Webhooks → Custom webhook**.
4. Click **Add** to create a new webhook and copy the webhook URL.

### 2. Connect This Form

1. Open `index.html` in a code editor.
2. Find this part:

   ```html
   <form id="lead-form" action="YOUR_MAKE_WEBHOOK_URL" method="POST">
   ```

3. Replace `YOUR_MAKE_WEBHOOK_URL` with the webhook URL you copied from Make.
4. Host this `index.html` file anywhere (for example: GitHub Pages, Netlify, Vercel, or any static hosting).
5. Open the hosted URL in your browser.

### 3. Send Test Data to Make

1. In Make, **turn ON** the scenario or click **Run once**.
2. Go to your hosted form page.
3. Fill `Name` and `Email`.
4. Submit the form.
5. Go back to Make – you should see the webhook module receive the data with fields:
   - `name`
   - `email`

### 4. Add Google Sheets Module

1. After the Webhook module, add a **Google Sheets → Add a row** module.
2. Connect your Google account.
3. Select the Sheet where you want to store leads.
4. Map the incoming data:
   - Sheet column for Name ← `name`
   - Sheet column for Email ← `email`

### 5. Add Email Confirmation Module

1. After the Google Sheets module, add **Gmail → Send an email** (or any email connector).
2. Set **To** = mapped `email` from the webhook.
3. Subject example: `Thanks for registering, {{name}}`.
4. Body example:

   ```
   Hi {{name}},

   Thanks for registering for NxtWave's Free Career Kickstarter Webinar.
   We'll share the joining link and next steps shortly.

   Regards,
   NxtWave Team
   ```

5. Map `{{name}}` from the webhook data.

### 6. Turn Scenario ON & Final Test

1. Turn **ON** the scenario in Make.
2. Submit the form again.
3. Confirm:
   - New row is added in Google Sheets.
   - You receive the confirmation email.

---

## How This Fits the Assignment

- **Form Setup**: `index.html` acts as your form; you can also recreate it inside Webflow with the same fields (`name`, `email`).  
- **Google Sheets Integration**: Done via the **Add a row** module in Make.  
- **Email Notification**: Done via **Send an email** module.  
- **Automation Setup**: You are using a **custom webhook** + correct data mapping from form → Make → Sheet → Email.

You still need to:
- Record an end-to-end demo video (form submit → sheet update → email).
- Make sure all links (form, sheet with responses, and video) are public.
