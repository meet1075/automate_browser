# Browser Automation Agent

An intelligent web automation agent that uses OpenAI Agents SDK with Playwright to perform automated browser interactions. This project demonstrates how to build an AI-powered browser automation system that can navigate websites, fill forms, and interact with web elements.

## Features

- **AI-Powered Navigation**: Uses OpenAI/Gemini models to intelligently navigate websites
- **Automated Form Filling**: Efficiently fills multiple form fields in batch operations
- **Screenshot Capture**: Takes screenshots for verification and debugging
- **Element Interaction**: Finds and clicks buttons, links, and other interactive elements
- **Smart Scrolling**: Automatically scrolls to reveal hidden content
- **Error Handling**: Robust error handling with detailed logging

## Prerequisites

- Node.js 18 or higher
- pnpm package manager
- Gemini API key (configured to work with OpenAI-compatible endpoints)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd meet1075-automate_browser
```

2. Install dependencies:
```bash
pnpm install
```

3. Create a `.env` file in the root directory:
```env
GEMINI_API_KEY=your_gemini_api_key_here
```

## Usage

### Basic Example

The included example demonstrates automated signup on a website:

```bash
node index.js
```
