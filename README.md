
# Kemoo – AI QnA Bot

A chatbot web app built with Python, Streamlit, LangChain and Google Gemini.

## Features
- Chat interface in the browser
- Remembers earlier messages in the conversation
- API key kept in a `.env` file, not in the code

## How to run
1. Install libraries:
   ```
   python -m pip install streamlit langchain-google-genai python-dotenv
   ```
2. Create a `.env` file with your key:
   ```
   GOOGLE_API_KEY=your_key_here
   ```
3. Start the app:
   ```
   python -m streamlit run qnabot.py
   ```

## Credits
Base code from Prateek Mishra's course repo (MIT license):
https://github.com/techsimpluslearning/Complete-GenAI-Course-Python-Langchain

My changes: added conversation memory, updated the Gemini model, and renamed the bot.
