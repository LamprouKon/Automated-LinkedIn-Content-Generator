# 🤖 Automated LinkedIn Content Generator

---

## 📌 Project Overview

This smart automation workflow transforms a simple spreadsheet into an AI-powered content creation engine.

It scans for pending article ideas and generates LinkedIn posts based on web research and OpenAI , ready to scale your thought leadership.

---

## 🎯 Use Case

You maintain a list of article ideas in **Google Sheets** , each with a title and status ("To do", "Completed", etc.).

This automation:

- Detects ideas marked as **“To do”**
- Conducts AI-powered web research using **Tavily**
- Generates a LinkedIn-style post using **OpenAI**
- Writes the completed content back into the same row
- Updates the status to **“Completed”**

---

## ⚙️ Tech Workflow  
*(Simplified for a general audience)*

**1️⃣ Trigger**  
User clicks *"Execute Workflow"* to begin content creation.

**2️⃣ Scan Sheet**  
The system reads a Google Sheet with article ideas.

**3️⃣ Detect Topic**  
It finds the first topic marked as **"To do"**.

**4️⃣ Web Search**  
Tavily performs an AI-powered search to gather relevant information.

**5️⃣ Content Creation**  
OpenAI generates a LinkedIn-style post based on the search results.

**6️⃣ Save & Update**  
The final content is written back into the sheet and marked as **"Completed"**.

---

## 🧩 Tools Used

- 📊 **Google Sheets** — Stores your content pipeline  
- 🔎 **Tavily API** — AI-powered web search (retrieves recent, relevant data)  
- 🧠 **OpenAI Chat Model** — Converts research into polished, engaging content  
- ⚙️ **n8n AI Agent** — Coordinates logic, memory, and prompt chaining  

---

## 🔎 Why Tavily?

Tavily is an AI-powered web search API that brings up-to-date, relevant summaries from across the web.

It ensures AI-generated content is:

- Fact-grounded  
- Context-enriched  
- Less prone to hallucinations  
- Free from generic fluff  

---

## 🖼️ Visual Preview

<img width="735" height="227" alt="Google Sheet preview" src="https://github.com/user-attachments/assets/c6951bf3-bda9-4583-93ab-c56505a265ff" />

The workflow scans this Google Sheet to identify article ideas marked as **“To do”**, and automatically generates draft content using AI.

<br/>

<img width="733" height="210" alt="n8n workflow preview" src="https://github.com/user-attachments/assets/94338bb4-8bc6-42d4-9a66-3f3014ee43e5" />

Automated flow in n8n connecting **Google Sheets, Tavily, and OpenAI**.  
It fetches pending topics, performs AI-powered research, generates a LinkedIn post, and updates the original sheet.

---

## 🚀 Summary

This automation transforms a simple content pipeline into a fully AI-powered writing assistant.

By connecting **Google Sheets**, **Tavily**, and **OpenAI** through **n8n**, it:

- Identifies pending article ideas  
- Enriches them with real-time web context  
- Generates ready-to-publish LinkedIn posts  

It is a scalable and efficient solution for thought leadership and content marketing — without manual effort.
