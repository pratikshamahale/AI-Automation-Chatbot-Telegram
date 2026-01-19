# AI-Automation-Chatbot-Telegram

## 📌 Project Overview
This project demonstrates an **AI-powered Telegram bot** built using **n8n** automation.  
The bot listens to incoming Telegram messages, processes them using an **AI Agent (OpenAI Chat Model)**, optionally enriches responses with external tools like **Wikipedia**, and sends intelligent replies back to the user automatically.



<img width="1906" height="943" alt="Screenshot 2026-01-19 182838" src="https://github.com/user-attachments/assets/473c9aff-badd-47db-8e1f-f8032c190e5b" />

<img width="1558" height="776" alt="image" src="https://github.com/user-attachments/assets/4c926a17-926a-4195-be45-a2c2e90d372f" />


This project is suitable for:
- AI learning projects
- College mini projects
- Telegram assistant bots
- No-code / low-code automation demos

---

## 🧠 How the Automation Works

The workflow consists of the following main components:

### 1️⃣ Telegram Trigger
- Listens for **new incoming messages**
- Entry point of the workflow
- Trigger event: `Updates: message`

### 2️⃣ AI Agent
- Core logic of the automation
- Uses **OpenAI Chat Model** to generate responses
- Maintains **chat memory** for conversation context
- Uses a **tool output parser** to format replies

#### Connected Resources:
- **OpenAI Chat Model** – AI-generated answers
- **Wikipedia Tool (optional)** – Fetches factual information

### 3️⃣ Send Telegram Message
- Sends the AI-generated response back to the user
- Uses Telegram `sendMessage` API

---

## 🔁 Workflow Diagram
User Message (Telegram)
      ↓
Telegram Trigger
      ↓
AI Agent (OpenAI + Memory + Tools)
      ↓
Send Text Message (Telegram)



---

## ⚙️ Technologies Used

- **n8n** – Workflow automation platform
- **Telegram Bot API** – Messaging platform
- **OpenAI Chat Model** – AI responses
- **Wikipedia API** – External knowledge source

---

## 🚀 Features

- Real-time Telegram message handling
- AI-powered intelligent replies
- Conversation memory support
- Extendable with external tools
- Fully automated workflow

---

## 🛠 Setup Instructions

### Prerequisites
- n8n (cloud or self-hosted)
- Telegram Bot Token (from `@BotFather`)
- OpenAI API Key

### Steps
1. Create a Telegram bot using **@BotFather**
2. Add Telegram credentials in n8n
3. Add OpenAI API credentials in n8n
4. Import or create the workflow in n8n
5. Connect nodes as per the workflow
6. Activate the workflow
7. Start chatting with your Telegram bot 🎉

