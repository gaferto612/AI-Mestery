# 🐍 Python AI Exercises

Six beginner-friendly Python snippets that demonstrate core patterns. Read, modify, run, learn.

## Setup (once)

```bash
pip install anthropic
export ANTHROPIC_API_KEY="sk-ant-..."   # Get a free key at console.anthropic.com
```

> All examples use the Anthropic SDK. The exact same patterns work with the `openai` package — just change the import, client, and method names.

---

## Exercise 1 — Your first 10 lines

Get Claude to respond to a single prompt.

```python
from anthropic import Anthropic

client = Anthropic()

response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=300,
    messages=[
        {"role": "user", "content": "In one paragraph, explain how a transformer works."}
    ],
)

print(response.content[0].text)
```

**Try modifying:**
- Change the prompt to something specific to your work
- Lower `max_tokens` to 100 — how does that change the answer?
- Add `system="You are a 5th grade science teacher."` to the call

---

## Exercise 2 — Multi-turn conversation

LLMs are stateless — you have to send the whole history each time.

```python
from anthropic import Anthropic

client = Anthropic()
history = []

def chat(user_msg: str) -> str:
    history.append({"role": "user", "content": user_msg})
    response = client.messages.create(
        model="claude-opus-4-7",
        max_tokens=500,
        system="You are a Socratic tutor. Don't give answers — ask leading questions.",
        messages=history,
    )
    reply = response.content[0].text
    history.append({"role": "assistant", "content": reply})
    return reply

print(chat("Help me understand how recursion works."))
print()
print(chat("I think I understand the base case. What's next?"))
```

**Try modifying:**
- Add a loop so you can chat from your terminal
- Track total tokens used across the conversation
- Add `print(f"[turn {len(history)//2}]")` before each response

---

## Exercise 3 — Streaming responses

For better UX, stream the response as it generates rather than waiting for the full thing.

```python
from anthropic import Anthropic

client = Anthropic()

with client.messages.stream(
    model="claude-opus-4-7",
    max_tokens=500,
    messages=[{"role": "user", "content": "Write a short story about a lighthouse."}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
print()
```

**Try modifying:**
- Add a typing-indicator effect: print a dot every few chunks
- Save the streamed output to a file as it arrives

---

## Exercise 4 — Structured output (JSON)

For programmatic use, ask for JSON and parse it.

```python
import json
from anthropic import Anthropic

client = Anthropic()

prompt = """Analyze this customer feedback and return JSON only — no markdown.

Feedback: "App crashed twice during my demo. Looking embarrassing."

Schema:
{
  "sentiment": "positive" | "neutral" | "negative",
  "severity": 1-5,
  "categories": ["bug", "performance", "ux", "billing", "other"],
  "suggested_response_tone": "apologetic" | "matter-of-fact" | "celebratory"
}"""

response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=300,
    messages=[{"role": "user", "content": prompt}],
)

text = response.content[0].text.strip()
# Strip ```json fences if present
if text.startswith("```"):
    text = text.split("```")[1].lstrip("json").strip()

data = json.loads(text)
print(f"Sentiment: {data['sentiment']}")
print(f"Severity: {data['severity']}/5")
print(f"Tone to use: {data['suggested_response_tone']}")
```

**Try modifying:**
- Process a list of 10 feedback items in a loop
- Aggregate severities into a histogram
- Catch `json.JSONDecodeError` and retry with a stricter instruction

---

## Exercise 5 — Working with files

Send a PDF or image directly to the model.

```python
import base64
from pathlib import Path
from anthropic import Anthropic

client = Anthropic()

pdf_path = Path("your-paper.pdf")
pdf_data = base64.standard_b64encode(pdf_path.read_bytes()).decode("utf-8")

response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=1000,
    messages=[{
        "role": "user",
        "content": [
            {
                "type": "document",
                "source": {"type": "base64", "media_type": "application/pdf", "data": pdf_data}
            },
            {"type": "text", "text": "Summarize this in 5 bullets. Cite page numbers."}
        ]
    }],
)

print(response.content[0].text)
```

**Try modifying:**
- Replace with an image (`media_type` becomes `image/jpeg` or `image/png`, `type` becomes `image`)
- Loop over a folder of PDFs and produce a summary index
- Save each summary to a separate `.md` file

---

## Exercise 6 — A mini agent (tool use)

Give the model the ability to call your own Python functions.

```python
import json
from anthropic import Anthropic

client = Anthropic()

# Define some "tools" — Python functions the model can call
def get_weather(city: str) -> dict:
    # In real life this would hit an API. Mocked for the example.
    fake_weather = {"Aalborg": {"temp": 8, "condition": "rainy"},
                    "Tokyo": {"temp": 22, "condition": "sunny"}}
    return fake_weather.get(city, {"temp": "?", "condition": "unknown"})

tools = [{
    "name": "get_weather",
    "description": "Get the current weather for a city.",
    "input_schema": {
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"]
    }
}]

messages = [{"role": "user", "content": "What should I wear in Aalborg today?"}]

while True:
    response = client.messages.create(
        model="claude-opus-4-7",
        max_tokens=500,
        tools=tools,
        messages=messages,
    )

    if response.stop_reason == "tool_use":
        # The model wants to call a tool. Find which one.
        tool_block = next(b for b in response.content if b.type == "tool_use")
        if tool_block.name == "get_weather":
            result = get_weather(**tool_block.input)
            messages.append({"role": "assistant", "content": response.content})
            messages.append({
                "role": "user",
                "content": [{
                    "type": "tool_result",
                    "tool_use_id": tool_block.id,
                    "content": json.dumps(result),
                }]
            })
            continue

    # Final response — print it
    text = next(b.text for b in response.content if b.type == "text")
    print(text)
    break
```

**This is the foundation of every "AI agent."** The model decides when to call a tool, you execute it, you give the result back, the model continues.

**Try modifying:**
- Add a second tool: `get_calendar(date: str)` returning fake events
- Ask: "What's my day look like and should I bring an umbrella?"
- Add print statements to watch the model's decision process

---

## What you've learned

- How to call an LLM from Python
- How to maintain conversation state
- How to stream for better UX
- How to get structured (JSON) output
- How to send files and images
- The agent loop pattern

This is the foundation of every AI-powered Python app you'll build. Combine these patterns and you're 80% of the way to most production systems.

---

<table>
<tr>
<td align="left"><a href="../prompting/README.md">← Prompting exercises</a></td>
<td align="right"><a href="../workflow/README.md">Workflow exercises →</a></td>
</tr>
</table>
