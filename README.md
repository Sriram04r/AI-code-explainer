# AI Code Explainer

AI Code Explainer is a web application built with Flask that leverages the Groq API (using the Llama 3.3 70B model) to provide intuitive and thematic explanations of code snippets.

## Features

- **Thematic Explanations:** When provided with valid code, the AI explains the logic step-by-step using a real-world analogy (e.g., "General Everyday Life").
- **Error Detection:** If the provided code contains bugs or invalid syntax, the AI skips analogies and provides direct technical feedback on what went wrong and how to fix it.
- **Predicted Output:** Displays the exact expected output of the code upon execution.

## Requirements

- Python 3.x
- Flask
- Python-dotenv
- Groq Python Client

## Setup & Running Locally

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Set up environment variables:**
   Ensure you have a `.env` file in the root directory with your Groq API key:
   ```env
   GROQ_API_KEY=your_api_key_here
   ```

3. **Run the application:**
   ```bash
   python app.py
   ```
   The server will start on `http://127.0.0.1:5000/`.
