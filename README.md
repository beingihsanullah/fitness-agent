# Smart Fitness Research and Task Agent (LangGraph)

A LangGraph agent for the **Fitness** domain, built in a Google Colab notebook (`Fitness_Agent_Step_by_Step_fixed.ipynb`). It can search real-time fitness news, explain concepts using Wikipedia, do safe calculations, tell the date and time for any time zone, manage notes, and calculate BMI, calories and protein.

## Tools (all 6)

| # | Tool | Name in code | What it does |
|---|------|--------------|--------------|
| 1 | Tavily Search | `tavily_search` | Real-time web and news search, returns results with source links |
| 2 | Wikipedia | `wikipedia_search` | Intro summary of a concept plus the page link |
| 3 | Calculator | `calculator` | Multi-step math using an AST whitelist. **No `eval()`** |
| 4 | Date and Time | `get_current_datetime` | Date, time and weekday for any IANA time zone, plus day of month and days in month |
| 5 | Notes Manager | `save_note`, `list_notes`, `search_notes`, `delete_note` | Notes stored in `notes.json` |
| 6 | Custom Tool (Fitness) | `fitness_calculator` | BMI, BMR (Mifflin-St Jeor), maintenance calories, goal calories, protein target |

### Calculator safety
The expression is parsed with Python's `ast` module. Only numbers, `+ - * / // % **`, parentheses, the constants `pi` and `e`, and the functions `sqrt, abs, round, min, max, floor, ceil` are evaluated. Anything else (imports, attribute access, strings, unknown functions) is rejected with an error message.

## How the agent works

```
START -> agent -> (tool calls?) --yes--> tools -> agent -> ...
                       \--no--> END
```

- `agent` node: the LLM (Groq) with all tools bound and a fitness system prompt.
- `tools` node: LangGraph `ToolNode` that runs the requested tools.
- `MemorySaver` keeps the whole chat in one conversation thread.
- If the model returns an unparsable tool call, the agent retries and then switches to a fallback model.

## Setup (Google Colab)

1. Open https://colab.research.google.com and choose **File > Upload notebook**, then select `Fitness_Agent_Step_by_Step_fixed.ipynb`.
2. Get two API keys:
   - Tavily: https://app.tavily.com
   - Groq: https://console.groq.com
3. In Colab, click the **key icon (Secrets)** in the left sidebar and add two secrets. Turn on *Notebook access* for both:
   - `TAVILY_API_KEY`
   - `GROQ_API_KEY`
4. The models are set in the settings cell:
   ```python
   LLM_MODEL = "groq:openai/gpt-oss-120b"
   LLM_FALLBACK_MODEL = "groq:qwen/qwen3.8-27b"
   ```
   Groq retires models often. If you see a "decommissioned" error, check https://console.groq.com/docs/deprecations and change these two lines.
5. Run **Runtime > Run all**. The cells ask for input in the calculator section and the chat section.

## Usage

The notebook runs in this order:

1. **Setup:** installs packages and loads keys.
2. **Tools 1 to 6:** each tool has its own code cell and a test cell right below it that shows its output.
3. **Calculator:** separate cells for addition, subtraction, multiplication and division. Each asks you for two numbers.
4. **Agent:** builds the LangGraph agent with all tools.
5. **Challenge scenario:** one conversation that runs:
   > "Search for the latest news in fitness, explain the main concept using Wikipedia, calculate how many days are left until the end of this month, and save a summary to my notes."

   The terminal prints each step (`[Step n] Tool called`, input, output), a `FINAL ANSWER`, and `Tools used (in order)`. The tools used are `tavily_search`, `wikipedia_search`, `get_current_datetime`, `calculator` and `save_note`.
6. **Saved note:** a cell prints `notes.json` so you can see the saved summary.
7. **Chat:** a loop where you type your own questions. Type `exit` to stop. Example prompts:
   - `I'm 25, male, 70 kg, 175 cm, train 4 times a week. How many calories to lose weight?`
   - `What time and day is it in New York?`
   - `List my notes` / `Search my notes for protein` / `Delete note 1`
   - `Explain progressive overload using Wikipedia`

## Notes
- Fitness output is general information, not medical advice.
- Never put your API keys in the notebook or the repo. Use Colab Secrets.
