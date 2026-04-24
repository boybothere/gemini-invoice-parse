# Gemini Invoice Parser 

A lightweight, multimodal web application that leverages Google's Gemini AI to instantly extract data, read totals, and answer questions from uploaded invoice images. 

Built with Streamlit and the Google GenAI SDK, this tool serves as a foundational prototype for automated data entry and document intelligence.

## Live Output Showcase
<img width="510" height="844" alt="image" src="https://github.com/user-attachments/assets/adff573f-d868-412b-849e-fbf658d63e98" />
<img width="559" height="907" alt="image" src="https://github.com/user-attachments/assets/2bfc8cf6-3cee-4273-b434-764ebe58348f" />
<img width="411" height="926" alt="image" src="https://github.com/user-attachments/assets/6c25a7ac-3998-49be-891c-bc7ec1891f63" />


## Features
* **Multimodal Processing:** Upload raw images of invoices or receipts (JPG, PNG).
* **Natural Language Querying:** Ask specific questions about the document (e.g., "What is the total tax amount?" or "Who is the vendor?").
* **Secure Architecture:** Built-in `.env` integration to keep API keys safe from version control.

## Tech Stack
* **Frontend UI:** [Streamlit](https://streamlit.io/)
* **AI Engine:** Google Gemini (`gemini-3.1-pro-preview` / `gemini-3-flash-preview`)
* **Image Processing:** Pillow (PIL)
* **Environment Management:** `python-dotenv`

## Local Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/gemini-invoice-parser.git](https://github.com/yourusername/gemini-invoice-parser.git)
   cd gemini-invoice-parser
