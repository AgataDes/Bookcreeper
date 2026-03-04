# <img src="./Creeper_book_logo.png" width="75" align="center"> Bookcreeper


## 🖼️ Workflow Preview
![Workflow Screenshot](./Screen_Workflow_Recipe.png)
*Visual representation of the n8n nodes and logic.*

![n8n](https://img.shields.io/badge/Automation-n8n-FF6C37?style=flat-square&logo=n8n)
![Ollama](https://img.shields.io/badge/AI-Ollama-white?style=flat-square)
![Llama3.2-Vision](https://img.shields.io/badge/Model-Llama_3.2_Vision-blue?style=flat-square)

An intelligent automation pipeline that transforms your Discord channel into a personal expense tracker. It uses a local **Vision Large Language Model (Llama 3.2 Vision)** to analyze receipt photos and log them into Google Sheets.


## 🎯 Why This Project?
Managing home finances and manual data entry is tedious. This tool acts as an **AI Accountant** that:
- **Never lose a receipt again:** Simply take a quick photo the moment you get it, and the system archives it instantly.
- **Detailed expense tracking:** Perfect for those who love having their spending data neatly organized in spreadsheets for further analysis.
- **Processes images with Llama 3.2 Vision:** Extracts structured data (shop name, date, total, and items) even from messy or crumpled receipts.
- **Ensures 100% Privacy:** Your financial documents are processed locally via Ollama, never leaving your private infrastructure.
- **Mobile-First Experience:** No need for complex apps—just snap a photo and post it to Discord; the system handles the rest.

## 🛠️ Tech Stack
- **Orchestration:** [n8n](https://n8n.io/)
- **AI Model:** [Llama 3.2 Vision](https://ollama.com/library/llama3.2-vision) via **Ollama**
- **Input/Output:** Discord API & Google Sheets API

## 🔄 How it Works
1. **Trigger:** The workflow fetches the latest message with an attachment from a specific Discord channel.
2. **Data Acquisition:** It downloads the raw binary image from Discord's CDN for AI processing.
3. **AI Vision Analysis:** The image is sent to Llama 3.2 Vision to extract: Shop Name, Date, Total, and Product List.
4. **Data Sanitization:** A JavaScript node normalizes dates (DD.MM.YYYY to ISO) and fixes decimal separators (commas to dots).
5. **Storage:** The cleaned data is appended as a new row in a Google Sheets spreadsheet.

## 🚀 Setup
1. **Ollama:** Download and run `ollama run llama3.2-vision`.
2. **Discord:** Create a Bot, invite it to your server, and obtain the Channel ID.
3. **Google Sheets:** Create a sheet.
4. **Import:** Import the `workflow.json` file into n8n and configure your credentials.

---
*Created to showcase the power of Local Vision AI and automated personal finance tracking.*