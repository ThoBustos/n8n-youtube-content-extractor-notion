# YouTube Content Extractor to Notion

An n8n workflow that automatically extracts YouTube video transcripts, summarizes them using AI, and saves the summaries to Notion.

![Workflow Overview](Screenshot%202025-10-07%20at%2014.41.52.png)

## Overview

This n8n workflow automates the process of:
1. Taking YouTube video URLs as input
2. Extracting transcripts using youtube-transcript.io API
3. Processing content through Google Gemini AI (with 1M+ token context window)
4. Generating concise summaries with key takeaways
5. Automatically appending summaries to a Notion document

## Features

- **Batch Processing**: Process multiple YouTube videos in sequence
- **High Context Window**: Leverages Gemini's large context window for full transcript analysis
- **Smart Summarization**: Extracts key quotes, highlights, and takeaways
- **Automatic Documentation**: Saves all summaries directly to Notion
- **Structured Output**: Consistent formatting with title, channel, date, and key insights

## Workflow Components

### 1. Manual Trigger
Starts the workflow manually when you click "Execute workflow"

### 2. YouTube Links Input
Contains the list of YouTube URLs to process

### 3. Split Out & Loop
Processes each YouTube URL individually in sequence

### 4. Video ID Extraction (Code Node)
Extracts the video ID from YouTube URLs using regex pattern matching

### 5. Transcript Fetching (HTTP Request)
Calls youtube-transcript.io API to fetch full video transcripts

### 6. Data Processing (Code1 Node)
Formats the transcript data with metadata:
- Video title
- Channel name
- Description
- Publish date
- Full transcript text

### 7. AI Summarization (Gemini)
Processes transcripts through Google Gemini 2.5 Pro to create:
- TLDR summary (max 2 sentences)
- Best quotes from the video
- Bullet list of key takeaways
- Output limited to 1500 characters for conciseness

### 8. Notion Integration
Appends the AI-generated summary to your specified Notion page

## Prerequisites

- n8n instance (self-hosted or cloud)
- YouTube Transcript API access (youtube-transcript.io)
- Google Gemini API key
- Notion integration with API key
- A Notion page to append summaries

## Installation

1. **Import the Workflow**
   - Open your n8n instance
   - Go to Workflows → Import
   - Upload the `Video Content Extractor.json` file

2. **Configure API Credentials**

   **YouTube Transcript API:**
   - Get your API key from [youtube-transcript.io](https://www.youtube-transcript.io)
   - In n8n, update the HTTP Request node with your Authorization header

   **Google Gemini:**
   - Obtain API key from [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Add credentials in n8n under "Gemini Thomas" (or create new)

   **Notion:**
   - Create an integration at [Notion Developers](https://www.notion.so/my-integrations)
   - Share your target Notion page with the integration
   - Add Notion credentials in n8n

3. **Update Target Notion Page**
   - In the "Append a block" node, update the URL to your Notion page
   - Ensure the page is shared with your Notion integration

## Usage

1. **Add YouTube URLs:**
   - Edit the "YouTube Links" node
   - Add your YouTube video URLs to the `youtube_links` array

2. **Execute the Workflow:**
   - Click "Execute Workflow" button
   - The workflow will process each video sequentially

3. **Check Your Notion Page:**
   - Summaries will be automatically appended
   - Each summary includes video metadata and AI-generated insights

## Example Output

```
**Title:** Understanding AI Safety | Channel Name | 2024-03-15
**Link:** https://www.youtube.com/watch?v=example

**TLDR:** This video explores current AI safety challenges and proposes 
practical solutions for alignment. Key focus on interpretability and 
robust testing frameworks.

**Best Quotes:**
• "AI safety isn't just about preventing harm, it's about ensuring benefit"
• "We need to think about alignment at every stage of development"

**Key Takeaways:**
• Importance of interpretable AI models for safety verification
• Need for standardized testing protocols across the industry
• Balance between capability advancement and safety measures
• Community collaboration is essential for progress
```

## Configuration Options

### Customize AI Prompt
Edit the prompt in the Gemini node to adjust:
- Summary length
- Focus areas
- Output format
- Specific information to extract

### Batch Size
Modify the "Loop Over Items" node to process videos in different batch sizes

### Output Destination
Change the Notion page URL in the "Append a block" node to save to different pages

## Troubleshooting

**Transcript API Errors:**
- Verify API key is correct
- Check if video has closed captions available
- Ensure API rate limits aren't exceeded

**Gemini API Issues:**
- Confirm API key is valid
- Check quota limits
- Verify model name is correct (gemini-2.5-pro)

**Notion Integration:**
- Ensure page is shared with integration
- Verify block ID/URL is correct
- Check Notion API permissions

## Contributing

Feel free to submit issues, fork the repository, and create pull requests for any improvements.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

Created by [Thomas](https://www.linkedin.com/in/thomasbustos/)

## Acknowledgments

- [n8n](https://n8n.io) for the workflow automation platform
- [youtube-transcript.io](https://www.youtube-transcript.io) for transcript API
- Google Gemini for AI summarization
- Notion for documentation storage