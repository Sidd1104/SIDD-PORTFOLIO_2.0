# 🌐 SIDD PORTFOLIO 2.0

A modern, fully responsive **developer portfolio** built with **Next.js**, showcasing projects, skills, and achievements — featuring a **fully automated contact system** integrated with **Zapier** for instant email confirmations and message forwarding.

---

## 🚀 Overview

**SIDD PORTFOLIO 2.0** is not just a personal website — it’s an automation-powered professional platform that streamlines communication and demonstrates end-to-end development, deployment, and integration skills.

Visitors can reach out via the contact form, and their messages are automatically processed and confirmed through a **Zapier webhook**, sending real-time confirmation emails without manual intervention.

---

## ⚙️ Tech Stack

| Area | Technologies |
|------|---------------|
| **Frontend** | Next.js 14, React, TypeScript |
| **Styling** | Tailwind CSS |
| **Backend / API** | Next.js API Routes |
| **Automation** | Zapier (webhook integration for email confirmation) |
| **Deployment** | Vercel |
| **Version Control** | Git + GitHub |   

---

## 🧩 Key Features

- ✨ **Modern UI/UX** — Clean, minimal, and fully responsive design.
- 🔒 **Validated Contact Form** — Real-time form validation with clear error handling.
- ⚡ **Automation via Zapier** — Instantly triggers workflows to send confirmation emails and notifications.
- 🧠 **Serverless Architecture** — Built using Next.js API routes (no external server required).
- ☁️ **Deployed on Vercel** — Fast, secure, and globally distributed.
- 🧾 **Centralized Logging** — Contact submissions are logged and timestamped before forwarding.

---

## 🔄 Automation Flow (Zapier Integration)

1. Visitor submits the **Contact Me** form.  
2. Data is sent to `/api/contact` — validated and processed.  
3. The backend forwards the payload to **Zapier Webhook**.  
4. Zapier triggers an email automation workflow:  
   - Sends a personalized confirmation email to the visitor.  
   - Sends a notification email to the portfolio owner.  
5. All handled automatically — no manual steps required.

---

## 🧠 API Endpoint

**Route:** `/api/contact`

**Method:** `POST`  
**Content-Type:** `application/json`  

**Example Request:**
```bash
POST /api/contact
{
  "firstName": "Nehr",
  "lastName": "Joshi",
  "email": "xvzgh11@gmail.com",
  "phone": "1234567891",
  "message": "Hello! Just testing the portfolio contact form."
}
Response:

{
  "message": "Message sent successfully"
}

🛠️ Local Development

Clone the repository:

git clone https://github.com/Sidd1104/SIDD-PORTFOLIO_2.0.git


Navigate into the project folder:

cd SIDD-PORTFOLIO_2.0


Install dependencies:

npm install


Start the development server:

npm run dev


Open your browser and go to:
👉 http://localhost:3000

🌍 Deployment

This project is deployed on Vercel, which automatically builds and hosts the latest version of the repository’s main branch.

Deploy Steps:

Push your code to GitHub.

Connect your GitHub repo to Vercel
.

Deploy directly — Vercel handles everything.

📡 Zapier Setup

To recreate or edit the automation flow:

Go to Zapier Dashboard → Create Zap

Choose Trigger: “Catch Hook” (Webhooks by Zapier)

Copy the webhook URL and paste it in your /api/contact endpoint (zapierWebhook variable)

Add desired Actions (e.g., Gmail → Send Confirmation Email)

Test, publish, and watch it run automatically 🎉



👨‍💻 Author

👤 Siddhant Mohan Jha (SIDD)
💼 Frontend Developer | Automation Enthusiast
📧 your-siddmj07@gmail.com

🌐 https://sidd-portfolio-2-0.vercel.app/

🏁 License

This project is licensed under the MIT License — free to use and modify with proper attribution.

⭐ If you like this project, don’t forget to give it a star on GitHub!


