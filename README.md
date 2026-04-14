# Praktikum Wirtschaftsinformatik – Exercise Sheet 6
**Course:** Praktikum Wirtschaftsinformatik  
**Supervisor:** Prof. Dr. Mirjam Minor, M.Sc. Tolga Tel  

## Overview
End-to-end pipeline system that generates, evaluates and automatically 
corrects descriptive texts for BPMN process models using Haystack and 
a local LLM. Three specialized pipelines are connected into a self-correcting 
feedback loop.

## Pipeline Architecture

### 1. Generator Pipeline (Exercise 1a)
- Reads a `.bpmn` file and extracts all tasks, events and gateways via XML parsing
- Formats elements into a structured prompt with a few-shot example
- Generates a descriptive text using Ollama (LLaMA 3.1:8b)

### 2. Extractor Pipeline (Exercise 1b)
- Takes a descriptive text as input
- Uses structured JSON output with Pydantic validation (OutputValidator loop)
- Extracts tasks, gateways and events as structured data

### 3. Corrector Pipeline (Exercise 1d)
- Receives identified mistakes (missing/hallucinated elements)
- Instructs the LLM to correct the text accordingly
- Returns a corrected descriptive text

## Feedback Loop (Exercise 2)
BPMN File → Generator → Extractor → Compare vs Ground Truth
↑              |
Corrector ← Mistakes Found
|
No Mistakes / Max 5 Iterations → Final Text

## Files
- `Ex01_02.ipynb` – Main notebook (Exercises 1 & 2)
- `passenger_arrival.bpmn` – Sample BPMN model
- `passenger_arrival.txt` – Ground truth descriptive text

## Requirements
- Python 3.11+
- Haystack + haystack-integrations (Ollama)
- Pydantic, Colorama
- Ollama running locally on port 11434 with LLaMA 3.1:8b

## How to Run
1. Start Ollama: `ollama run llama3.1:8b`
2. Place `.bpmn` files in the same directory as the notebook
3. Run all cells – the feedback loop runs automatically