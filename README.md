# Discord AI Chatbot (n8n Workflow)

This project is an **n8n workflow** that connects **Discord** with **Google Gemini AI** to build an interactive chatbot.
It listens for messages prefixed with `!bot`, processes the input with Google Gemini, and returns the AI-generated response to the Discord channel.

Additionally, it handles **Discord’s 2000-character message limit** by dynamically splitting long responses into multiple messages.

---

## 📌 Features

* ✅ Listens to Discord messages starting with `!bot`
* ✅ Sends the message content to Google Gemini for AI-generated responses
* ✅ Maintains short-term context using **memory buffer**
* ✅ Automatically handles Discord’s **2000-character message limit**
* ✅ Dynamically splits and sends responses across multiple messages when needed

---

## 🛠️ Setup Instructions

1. **Import Workflow**

   * Open your n8n instance
   * Go to **Workflows → Import from File**
   * Upload the provided JSON file

2. **Configure Discord**

   * Create a Discord bot and invite it to your server
   * Add the bot token inside your **Discord Trigger** and **Discord Send Message** nodes

3. **Configure Google Gemini**

   * Obtain an API key from [Google AI Studio](https://aistudio.google.com/)
   * Add your key in the **Google Gemini Chat Model** node

4. **Activate the Workflow**

   * Turn on the workflow to start listening for messages

---

## 📂 Workflow Overview

* **Discord Trigger DND** → Listens for messages starting with `!bot`
* **Agent** → Prepares the AI prompt
* **Google Gemini Chat Model** → Generates AI response
* **Memory Buffer** → Maintains context of previous messages
* **Count Output String Length** → Calculates response length
* **If Node**

  * If `outputLength < 2000` → Sends directly
  * If `outputLength ≥ 2000` → Splits response via **Code node**
* **Code Node** → Splits long output into multiple messages
* **Send Messages** → Sends response(s) back to Discord

---

## 📌 Usage

In any Discord channel where the bot is active, type:

```
!bot <your question>
```

Example:

```
!bot What is the capital of France?
```

Bot Response:

```
Paris
```

---