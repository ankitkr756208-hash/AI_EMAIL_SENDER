# 📧 AI Email Sender

Generate and send professional emails instantly with AI. 🚀

AI Email Sender helps you create polished, professional emails for job applications, referrals, leave requests, business communication, and more. The application uses Google Gemini AI to generate email content and securely sends emails through your Gmail account using an App Password.

---

# ✨ Features

* 🤖 AI-powered professional email generation
* 📩 Send emails directly from your Gmail account
* 🔒 Secure authentication using Gmail App Password
* ✍️ Generate emails for multiple purposes:

  * Job Applications
  * Referral Requests
  * Leave Applications
  * Business & Professional Communication
* ⚡ Simple and user-friendly Streamlit interface

---

# 🛠️ Tech Stack

* Python
* Streamlit
* Agno Agent
* Google Gemini API
* SMTP (Gmail)

---

# 🚀 Getting Started

## 1. Clone the Repository

```bash
git clone https://github.com/ankitkr756208-hash/AI_EMAIL_SENDER.git
cd AI_EMAIL_SENDER
```

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

## 3. Create a `.env` File

Create a `.env` file in the project root and add:

```env
GOOGLE_API_KEY=your_google_gemini_api_key
SENDER_EMAIL=your_email@gmail.com
SENDER_PASSKEY=your_gmail_app_password
```

## 4. Run the Application

```bash
streamlit run app.py
```

---

# 🔐 Secure Email Sending

For security reasons, this project **does not use your Gmail password**.

Instead, it uses a **Gmail App Password**.

**Never share your App Password or API Key.**

---

# 📌 Use Cases

* Job Application Emails
* Referral Requests
* Leave Applications
* Internship Requests
* Professional Follow-up Emails
* Business Communication

---

# 📂 Project Structure

```text
AI_EMAIL_SENDER/
│── app.py
│── requirements.txt
│── .env
│── README.md
└── assets/
```

---

# 🚀 Future Improvements

* 📄 Email preview before sending
* 📎 Resume and document attachment support
* 📝 Multiple email templates
* 📚 Email history
* 🌍 Multi-language support
* 🎨 Rich text editor
* 📧 Scheduled email sending

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Push the branch
5. Open a Pull Request

---

# 👨‍💻 Author

**Ankit Kumar**

* GitHub: https://github.com/ankitkr756208-hash

---

# ⭐ Support

If you found this project useful, please consider giving it a **⭐ Star** on GitHub. It helps support the project and motivates future improvements.
