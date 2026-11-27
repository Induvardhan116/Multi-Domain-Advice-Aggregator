# Multi-Domain-Advice-Aggregator
Multi-agent AI system that routes Health, Finance, and Legal questions to specialized agents with safety filtering, web research, and LangSmith observability.  TECHNOLOGIES Python CrewAI LangChain OpenRouter Tavily LangSmith Google Colab


# Multi-Domain Advice Aggregator with Safety Layers

## Overview

The Multi-Domain Advice Aggregator is an AI-powered multi-agent system designed to answer questions from different domains, including Health, Finance, and Legal.

The system uses an intelligent orchestrator to identify the domain of a question and route it to the appropriate specialized AI agent. Safety layers help detect emergency situations and potentially harmful or malicious inputs before processing.

## Key Features

- **Intelligent Question Routing:** Classifies user questions into Health, Finance, Legal, or Unsupported categories.
- **Specialized AI Agents:** Separate agents handle health, finance, and legal information.
- **Safety Filtering:** Detects emergency-related keywords and basic prompt-injection attempts.
- **Web Research:** Uses Tavily Search to retrieve relevant information.
- **LangSmith Monitoring:** Tracks workflow execution, agent activities, and tool calls.
- **Responsible AI:** Includes domain-specific restrictions to avoid unsafe medical, financial, and legal advice.

## Architecture

User Question → Safety Layer → Orchestrator Agent → Domain Classification → Specialized Agent → Web Search → Final Response

## Technology Stack

- Python
- CrewAI
- LangChain
- OpenRouter
- Tavily Search API
- LangSmith
- Google Colab

## Supported Domains

1. Health – General health information without diagnosis or prescriptions.
2. Finance – Financial education without guaranteed investment returns.
3. Legal – General legal information with jurisdiction awareness.

## Setup Instructions

1. Clone the repository.
2. Open the notebook using Google Colab.
3. Install the required dependencies.
4. Configure the following API keys in Google Colab Secrets:
   - OPENROUTER_API_KEY
   - TAVILY_API_KEY
   - LANGCHAIN_API_KEY
5. Run the notebook cells in order.
6. Enter your question and observe the agent routing and final response.
7. View execution traces in LangSmith.

## Monitoring and Evaluation

LangSmith is used to monitor the agent workflow, including safety checks, classification, specialist execution, web-search calls, and final responses.

Further evaluation can include domain-classification accuracy, response quality, safety performance, and human-expert assessment.

## Future Improvements

- Add more specialized domains.
- Improve safety detection using advanced guardrails.
- Introduce structured human-expert evaluation.
- Develop a web-based user interface.
- Add automated cross-domain accuracy and safety benchmarks.

## Disclaimer

This project provides general informational assistance and is not a replacement for qualified medical professionals, financial advisors, or legal practitioners.

## Author

**Induvardhan Reddy**

GitHub: https://github.com/Induvardhan116
