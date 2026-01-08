TalentScout – Intelligent Hiring Assistant Chatbot

 Project Overview
TalentScout is an intelligent hiring assistant chatbot designed to automate the initial screening process of candidates applying for technical roles.  
The chatbot interacts with candidates in a conversational manner, collects essential details, and generates relevant technical interview questions based on the candidate’s declared technology stack.

This project demonstrates the practical application of:
- Large Language Models (LLMs)
- Prompt engineering
- Conversational AI  
in a real-world recruitment scenario.

---

Installation Instructions

 Prerequisites
- Python 3.10+
- Streamlit 1.32+
- Git (for version control)
- Optional: Virtual environment (recommended)


# Clone the repository
git clone https://github.com/anushka /talentscout-hiring-assistant.git
cd talentscout-hiring-assistant


Usage Guide

Start the chatbot – Launch the Streamlit app and begin the conversation.

Provide personal info – Enter your name, email, and years of experience.

Declare your tech stack – List your primary technologies and proficiency levels.

Answer technical questions – The assistant generates role-specific questions dynamically.

Review summary – At the end, a structured summary with strengths, gaps, and fit score is displayed.

Export results – Transcripts and summaries are saved locally as JSON files.

Technical Details
Language: Python

Frontend: Streamlit

Backend: Python services + LLaMA-compatible LLM

Version Control: GitHub

Deployment: Local (cloud-ready)

System Flow:  
User → Streamlit UI → Prompt Engine → LLM → Response → UI

Prompt Design
Two categories of prompts:

Information Collection Prompts – Structured questions for candidate details.

Technical Question Prompts – Dynamic questions based on role, skills, and experience.

Challenges & Solutions
Context management: Solved with Streamlit session state.

Relevant question generation: Solved with dynamic prompt construction.

Privacy: No permanent storage; demo-only data handling.

demo link: https://drive.google.com/file/d/1NqDik9K2aupkea_Eg0U9tpQdmykcDjSk/view?usp=sharing
