# Text Analysis with Azure Language Service  

![Version: v1.0](https://img.shields.io/badge/version-v1.0-blue.svg)
![Status: Published](https://img.shields.io/badge/status-published-brightgreen.svg)

*Accessibility verified: screen-reader friendly, plain-language compliant*

Built as part of the [Applied AI Innovation and Research Enablement (AIRE) program](https://github.com/aire-program).

Understanding the language used in reports, interviews, or policy documents can reveal patterns that shape decisions and narratives. Artificial intelligence now makes large-scale text analysis possible without coding experience.  
This tutorial introduces the **Azure AI Language Service**, a Microsoft-first tool for extracting entities, key phrases, and sentiment from qualitative data. You’ll practice combining these results with Excel Copilot and Power BI to interpret, visualize, and validate insights responsibly.  
The focus is not just on automation but on critical interpretation—how to evaluate when the AI’s reading aligns or diverges from your own.

## What You’ll Learn
- Use **Azure AI Language Service** to analyze qualitative or policy text.  
- Extract entities, key phrases, and sentiment from uploaded documents.  
- Import AI outputs into **Excel Copilot** and **Power BI** for exploration and visualization.  
- Evaluate ethical and interpretive implications of AI-assisted analysis.  
- Reflect on your findings in [`/deliverables/REFLECTION.md`](deliverables/REFLECTION.md).  

## Tools You’ll Use
- **Azure AI Language Studio** – for entity extraction, key-phrase detection, and sentiment analysis.  
- **Excel Copilot** – to organize and summarize analysis results.  
- **Power BI** – to visualize patterns in text data ethically and transparently.  

## Prerequisites
- A Microsoft account with access to **Azure AI Language Studio** and **Power BI (free or education tier)**.  
- A short text dataset, such as policy summaries or interview transcripts.  
- Basic understanding of spreadsheet organization and file uploads.  

## Hands-On Build

### Step 1 – Access Azure AI Language Studio  
**What:** Go to [language.cognitive.azure.com](https://language.cognitive.azure.com) and sign in with your Microsoft credentials.  
**Why:** Azure AI Language Studio provides a no-code interface for performing text analysis securely.  
**Validate:** The dashboard displays options like “Text Analytics,” “Language Detection,” and “Sentiment Analysis.”

### Step 2 – Create a New Project  
**What:** Click **Create Project** and name it `text-analysis-demo`. Upload your text file or paste sample text into the provided field.  
**Why:** Projects help organize input data and analysis results for later export or review.  
**Validate:** The text displays in the preview window, confirming upload success.

### Step 3 – Run Key Phrase Extraction  
**What:** Select **Key Phrases** from the analysis options and run the process.  
**Why:** Identifying key phrases highlights recurring concepts and themes in qualitative data.  
**Validate:** A results table appears listing the most frequent or significant phrases.

### Step 4 – Extract Named Entities  
**What:** Choose **Entity Recognition** to identify people, organizations, locations, and key terms in your text.  
**Why:** Entity extraction allows researchers to quantify who and what is mentioned in documents.  
**Validate:** Entities are color-coded by type and listed in a structured output table.

### Step 5 – Analyze Sentiment  
**What:** Select **Sentiment Analysis** and execute the tool on the same text sample.  
**Why:** This evaluates tone—positive, negative, or neutral—across sentences or sections.  
**Validate:** The results include overall sentiment percentages and confidence scores.

### Step 6 – Export Results to Excel  
**What:** Click **Export** and select the Excel format (.xlsx). Open it in **Excel Copilot**.  
**Why:** Excel Copilot helps summarize AI-generated insights and allows you to add human interpretation.  
**Validate:** Columns display text, key phrases, sentiment, and entities ready for review.

### Step 7 – Visualize Insights in Power BI  
**What:** Import the Excel file into **Power BI** and create visualizations such as bar charts or word clouds.  
**Why:** Visualizing patterns helps compare AI-derived insights with manual interpretations.  
**Validate:** Each visualization updates dynamically as filters or selections change.

### Step 8 – Compare AI vs. Human Interpretation  
**What:** Review AI findings against your own reading of the text.  
**Why:** Evaluating divergence builds critical literacy about what AI can and cannot infer accurately.  
**Validate:** Note key differences in the `/deliverables/REFLECTION.md` file.

## Responsible AI Checklist
| Principle | Research Question |
|------------|--------------------|
| **Bias** | Does the AI assign sentiment differently based on topics or entities? |
| **Consent** | Were the texts analyzed collected and shared ethically? |
| **Provenance** | Can you trace where the data originated and how it was processed? |
| **Accessibility** | Are the visualizations and datasets accessible to all collaborators? |
| **Contextual Risk** | Could automated interpretation misrepresent nuanced findings? |

## Validate & Troubleshoot
- **Data upload error?** Ensure your text file is under 5MB and formatted as `.txt` or `.csv`.  
- **Empty output?** Remove formatting artifacts (e.g., quotation marks or unusual line breaks).  
- **Power BI import failure?** Save your Excel file in OneDrive before connecting to Power BI.  
- **Unexpected sentiment scores?** Review model explanations in Azure AI Studio for context.  

## Deliverable Checklist
- [ ] Analyzed text in Azure AI Language Studio.  
- [ ] Exported data to Excel Copilot for review.  
- [ ] Created Power BI visualizations.  
- [ ] Reflected on findings and AI-human comparison in `/deliverables/REFLECTION.md`.  

© 2025 Ethan Watrall. Licensed under the MIT License.
