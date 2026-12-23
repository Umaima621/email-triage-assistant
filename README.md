# AI Email Triage Assistant

An n8n workflow that uses Google Gemini to categorize incoming Gmail
messages and reply to selected ones.

## Problem
Sorting and answering email by hand takes time, and important messages
can get buried.

## How it works
1. Gmail Trigger detects a new email
2. The full message is fetched
3. Gemini analyzes it through a Basic LLM Chain
4. A JavaScript node processes the model's response
5. A Switch node checks the category: personal, security alert,
   assignment or promotional
6. An If node decides whether to send a reply: [add your condition]

## Tools
n8n, Gmail API, Google Gemini, JavaScript

## Setup
1. Import `email-triage-assistant.json` into n8n
2. Add your own Gmail and Gemini credentials
3. Test with a dummy inbox before activating

## Screenshot
![Workflow](workflow.png)

## Limitations
- All categories currently follow the same path after the Switch
- AI classification can be wrong
- Email content is sent to Google's Gemini API

## Planned improvements
- A separate action for each category
- Drafts for human review instead of automatic replies
- A fallback for unrecognized emails