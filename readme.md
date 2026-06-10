# LangChain Financial Assistant with Memory

A simple LangChain agent that uses custom tools and conversation memory to answer financial questions about Amazon's historical performance.

## Features

* Google Gemini-powered agent (`gemini-2.5-flash-lite`)
* Custom financial data retrieval tool
* Financial growth rate calculation tool
* Conversation memory using summary-based context
* Tool-calling with LangChain agents
* Command-line chat interface

## Tools

### `get_amazon_financial_facts`

Returns Amazon financial metrics for:

* 2021
* 2022
* 2023

Available data:

* Revenue
* Net Income
* AWS Revenue

### `calculate_growth_rate`

Calculates percentage growth between two values.

Example input:

```json
{
  "current": 574.8,
  "previous": 513.9
}
```

Example output:

```text
Growth rate: 11.85%
```

## Tech Stack

* LangChain
* Google Gemini
* Python
* Custom LangChain Tools

## How It Works

1. User asks a financial question.
2. The agent selects the appropriate tool.
3. Tool results are returned to the LLM.
4. A running conversation summary is maintained.
5. Future questions use the summary as memory context.

## Run

```bash
pip install langchain langchain-google-genai
```

Set your Google API key and run:

```bash
python langchain_tools_with_memory.py
```

## Example Questions

* What was Amazon's revenue in 2023?
* Compare Amazon revenue between 2022 and 2023.
* Calculate growth from 513.9 to 574.8.
* What was AWS revenue in 2021?

```
```
