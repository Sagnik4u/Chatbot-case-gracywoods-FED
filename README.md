# 💬 Chatbot Interface – Gracywoods Ltd.

An interactive web-based chatbot interface built using HTML, CSS, JavaScript, and the Google Material Icons API. It simulates a basic chat experience with asynchronous responses fetched from a mock API.

## 🚀 Features

- Toggleable chatbot popup UI
- "Thinking..." simulation before response
- Dynamic responses from a mock API
- Responsive input box with `Enter` key handling
- Auto-hiding initial toast notification
- Google Material Icons for styling and interaction

## 📁 Project Structure


📦chatbot-interface/
┣ 📄 index.html
┣ 📄 style.css
┣ 📄 script.js
┗ 📄 support\_agent\_FILL0\_wght400\_GRAD0\_opsz24.ico


## 🔧 Technologies Used

- **HTML5** – Markup structure
- **CSS3** – Styling and layout
- **JavaScript** – Chat logic and event handling
- **Google Fonts Icons** – Visual enhancement
- **MockAPI.io** – Simulated backend for responses

## 📷 Preview

![Chatbot Screenshot](screenshot.png) <!-- Replace with actual screenshot file if available -->

## 🛠 Setup Instructions

1. Clone the repository:

```bash
git clone https://github.com/yourusername/chatbot-interface.git
cd chatbot-interface
````

2. Open `index.html` in your browser.

> 💡 No build steps or server setup required. It's a purely frontend-based project.

## 🌐 API Reference

This project uses a sample endpoint from [MockAPI.io](https://mockapi.io/):

```
GET https://65ce364fc715428e8b40346d.mockapi.io/api/responses/chat
```

Expected Response Format:

```json
[
  {
    "id": "1",
    "response": "Thanks for asking! I'm still learning, but I'll try to get better."
  }
]
```

## 📌 Future Improvements

* Add persistent chat history using `localStorage`
* Integrate with a real chatbot backend (e.g., Dialogflow, Rasa, OpenAI)
* Add typing indicators and timestamps
* Enhance mobile UI/UX


---

Let me know if you want to include an actual screenshot, license file, or deploy it on GitHub Pages.
```
