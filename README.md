# 🤖 n8n Basic AI Chatbot (Llama 3.3 & Groq)

An interactive, AI-powered chatbot workflow built in [n8n](https://n8n.io/) using the LangChain integration. The chatbot leverages the **Llama 3.3 70B Versatile** model hosted on **Groq** for high-speed, high-quality, and context-aware responses.

This repository serves as a ready-to-import template to spin up a fully functioning AI agent in minutes.

---

## 📸 Project Showcase

### The n8n Workflow
Below is the workflow pipeline containing the chat trigger node, the LangChain AI Agent node, and the Groq Chat Model integration:

![n8n Workflow](./Workflow.png)

### Live Demo
Here is the chatbot interface interacting in real-time:

![Chatbot Demo](./Demo.png)

---

## 🛠️ How It Works

This chatbot is designed using a modular **Low-Code Agentic Architecture** within n8n:

1. **When chat message received (Trigger):** Initiates the session and receives the user's text inputs via a chat interface.
2. **AI Agent (LangChain Agent):** Processes the incoming prompt, maintains the conversational context, and routes queries to the LLM. It is initialized with the system instruction:
   > *"You are a chatbot. Reply to the user message..."*
3. **Groq Chat Model (LLM Provider):** Runs inference using **`llama-3.3-70b-versatile`** through Groq's low-latency API endpoint.

---

## 🚀 Setup & Installation

Follow these steps to deploy this chatbot inside your own n8n instance:

### Prerequisites
* A running **n8n** instance (Cloud, Desktop, or Docker).
* A **Groq API Key**. You can get one for free at the [Groq Console](https://console.groq.com/).

### Step-by-Step Guide
1. **Clone this repository:**
   ```bash
   git clone https://github.com/safkat000/basic-ai-chatbot.git
   cd basic-ai-chatbot
   ```

2. **Import to n8n:**
   * Open your n8n workspace.
   * Create a new blank workflow.
   * Click the **three dots** in the top-right corner and select **Import from File**.
   * Choose the `My workflow.json` file from this project directory.

3. **Configure Groq API Credentials:**
   * Double-click the **Groq Chat Model** node.
   * Click on the **Credential** dropdown, and select *Create New Credential*.
   * Paste your **Groq API Key** and save it.

4. **Test the Chatbot:**
   * Click the **Chat** button at the bottom-right or the **Test step** button inside the workflow.
   * Send a message to start chatting!
