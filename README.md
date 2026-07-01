# Multi_Agent_Content_Generator

A multi-agent AI content generation system built with CrewAI, OpenAI GPT-4o, and Streamlit. The application uses a collaborative team of AI agents to research, write, and edit SEO-optimized blog posts from a single topic input.

## Features

- Multi-agent workflow using CrewAI
- SEO keyword research and content planning
- Automated blog writing
- Content review and editing
- Sequential agent collaboration
- Streamlit-based user interface
- Markdown content generation
- Download generated content as Markdown
- Environment variable-based API key management

## Tech Stack

- Python
- CrewAI
- OpenAI GPT-4o
- LangChain OpenAI
- Streamlit
- python-dotenv

## How It Works

The system uses three specialized AI agents working together in a sequential workflow:

1. SEO Strategist
   - Analyzes the topic
   - Identifies semantic keywords
   - Creates a structured content outline

2. Content Writer
   - Uses the outline and keywords
   - Generates a complete blog article
   - Produces reader-friendly content

3. Chief Editor
   - Reviews the article
   - Improves readability and flow
   - Ensures SEO alignment
   - Produces the final publish-ready version
