# AI Code Review Agent (Full Project)

## File: requirements.txt
```txt
fastapi
uvicorn
openai
python-dotenv
jinja2
httpx
```

## File: .env.example
```env
OPENAI_API_KEY=your_key_here
MODEL=gpt-4o-mini
```

## File: app.py
```python
import os
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse, JSONResponse
from fastapi.templating import Jinja2Templates
from pydantic import BaseModel
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()
app = FastAPI(title='AI Code Review Agent')
templates = Jinja2Templates(directory='templates')
client = OpenAI(api_key=os.getenv('OPENAI_API_KEY'))
MODEL = os.getenv('MODEL','gpt-4o-mini')

class ReviewRequest(BaseModel):
    code_diff:str

@app.get('/', response_class=HTMLResponse)
def home(request: Request):
    return templates.TemplateResponse('index.html', {'request': request})

@app.post('/api/review')
def review(req: ReviewRequest):
    prompt = f'''You are a principal engineer. Review this code diff. Return markdown with sections: Summary, Bugs, Security, Performance, Refactor, Final Score(1-10).\n\n{req.code_diff}'''
    r = client.chat.completions.create(
        model=MODEL,
        messages=[{'role':'user','content':prompt}],
        temperature=0.2
    )
    text = r.choices[0].message.content
    return JSONResponse({'review': text})
```

## File: templates/index.html
```html
<!DOCTYPE html>
<html>
<head>
<meta charset='UTF-8'>
<title>AI Code Review Agent</title>
<style>
body{font-family:Arial;max-width:1000px;margin:40px auto;padding:20px;background:#f5f5f5}
textarea{width:100%;height:280px;padding:12px}
button{padding:12px 20px;background:#111;color:#fff;border:0;border-radius:8px;cursor:pointer}
#out{white-space:pre-wrap;background:#fff;padding:20px;margin-top:20px;border-radius:10px}
.card{background:#fff;padding:20px;border-radius:12px}
</style>
</head>
<body>
<div class='card'>
<h1>AI Code Review Agent</h1>
<p>Paste git diff / code below</p>
<textarea id='code'>def login(password):\n    if password=='123456':\n        return True</textarea><br><br>
<button onclick='run()'>Run Review</button>
<div id='out'></div>
</div>
<script>
async function run(){
 document.getElementById('out').innerText='Reviewing...';
 const res=await fetch('/api/review',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({code_diff:document.getElementById('code').value})});
 const data=await res.json();
 document.getElementById('out').innerText=data.review;
}
</script>
</body>
</html>
```

## File: README.md
```md
# AI Code Review Agent

GPT-powered code review tool for pull requests and diffs.

## Features
- Bug detection
- Security checks
- Performance suggestions
- Refactor recommendations
- Web UI + API

## Run
```bash
pip install -r requirements.txt
cp .env.example .env
uvicorn app:app --reload
```

Open http://127.0.0.1:8000
```

## File: .gitignore
```txt
.env
__pycache__/
*.pyc
```

