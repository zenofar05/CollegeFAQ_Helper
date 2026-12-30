# Design
## Flow
1. The browser sends the student's question to our Flask server.
2. The server checks that the question is not empty and not longer than 300 characters.
3. The server searches the FAQ file using word matching.
4. If no FAQ section is found, reply: "I do not know. Please contact the office."
5. If a section is found, ask the AI to answer using only that FAQ section.
6. If the AI is unavailable, show the FAQ section text instead.
7. Display the answer and its FAQ heading to the student.
## Files
| File | One job |
|------|---------|
| app.py | Web routes: page, API and health |
| service.py | Decides what to reply |
| faq.py | Reads the FAQ and finds a section |
| ai.py | Calls the AI model |
| limiter.py | Limits AI calls per minute |
| day4/faq.md | The approved FAQ text |
| templates/index.html | The web page |
| static/style.css | Colours and layout |
| tests/ | Automatic tests |
## Routes
| Route | Method | Gives |
|-------|--------|-------|
| / | GET, POST | The web page |
| /api/ask | POST | JSON: ok, answer, source, mode |
| /health | GET | JSON: status |
## Decisions
- Flask: small and easy to explain.
- Word matching, not a vector database: enough for a small FAQ.
- API key kept in an environment variable on the server.
- No database: the app stores no student data.

Approved by: ____________ 
Date: ______