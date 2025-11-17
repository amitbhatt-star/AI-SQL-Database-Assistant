🧠 AI SQL Database Assistant (Jupyter Notebook)

This project is a simple AI tool that lets you ask questions in plain English about a CSV dataset.
The notebook converts your question into a SQL query using an OpenAI GPT model, runs it on a SQLite database, and shows you the answer.

📌 What This Project Does

Load a CSV file into a SQLite database

Build a simple schema of the table

Convert English questions → SQL queries using GPT

Run the SQL query and show the results

(Optional) Explain the answer in simple English

Example questions:

“How many rows are in this dataset?”

“How many records are from 2020?”

“Show the top 5 states by incidents.”

🛠️ Requirements

Install dependencies:

pip install openai pandas sqlalchemy python-dotenv


You also need an OpenAI API key.

🔑 Setup

Inside the notebook, set your API key:

import os
os.environ["OPENAI_API_KEY"] = "YOUR_API_KEY_HERE"


(Do not upload your real key to GitHub.)

▶️ How to Use

Open the Jupyter notebook:

jupyter notebook


Run the cells in order.

Update the CSV path if needed.

Use:

ask_question("How many rows are in this dataset?")


The notebook will show:

The generated SQL query

The SQL result

A simple explanation