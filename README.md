# Text Analysis with Azure Language Service  

![Version: v1.0](https://img.shields.io/badge/version-v1.0-blue.svg)
![Status: Published](https://img.shields.io/badge/status-published-brightgreen.svg)

*Accessibility verified: screen-reader friendly, plain-language compliant*

Built as part of the [Applied AI Innovation and Research Enablement (AIRE) program](https://github.com/aire-program).

Understanding the language used in reports, interviews, or policy documents can reveal patterns that shape decisions and narratives. Artificial intelligence now makes large-scale text analysis possible without coding experience.  
This tutorial introduces **Azure Language**, a Microsoft-first tool for extracting entities, key phrases, and sentiment from qualitative data. You’ll practice combining these results with Excel Copilot and Power BI to interpret, visualize, and validate insights responsibly.  
The focus is not just on automation but on critical interpretation—how to evaluate when the AI’s reading aligns or diverges from your own.

## What You’ll Learn
- Use **Azure Language** to analyze qualitative or policy text.  
- Extract entities, key phrases, and sentiment from your text.  
- Import AI outputs into **Excel Copilot** and **Power BI** for exploration and visualization.  
- Evaluate ethical and interpretive implications of AI-assisted analysis.  
- Reflect on your findings in [`/deliverables/REFLECTION.md`](deliverables/REFLECTION.md).  

## Tools You’ll Use
- **Azure Language in Microsoft Foundry** – for entity extraction, key-phrase detection, and sentiment analysis.  
- **Excel Copilot** – to organize and summarize analysis results.  
- **Power BI** – to visualize patterns in text data ethically and transparently.  

## Prerequisites
- A work or school Microsoft account. Power BI does not accept personal accounts.  
- An Azure subscription for **Microsoft Foundry**.  
- **If you don’t see Copilot in Excel:** it depends on your Microsoft 365 license. You can paste your text or table into [Copilot Chat](https://copilot.cloud.microsoft) and use the same prompts.  
- A short text dataset, such as policy summaries or interview transcripts.  
- Basic understanding of spreadsheet organization and file uploads.  

> **What’s changing:** Microsoft is closing Language Studio, which this tutorial used before, on March 20, 2027. The same tools are now in Microsoft Foundry. Key phrase extraction and sentiment analysis will be retired on March 31, 2029.

## Hands-On Build

### Step 1 – Open the Language Playground  
**What:** Sign in at [ai.azure.com](https://ai.azure.com) and create a project named `text-analysis-demo`. In the left menu, select **Playgrounds**, then **Try Azure Language Playground**.  
**Why:** The Language Playground lets you analyze text without writing code.  
**Validate:** You see a row of tools at the top, including **Extract key phrases**, **Extract Named Entities**, and **Analyze sentiment**.

### Step 2 – Add Your Text  
**What:** Paste a short passage from your text into the center of the page. Remove names and other private details first.  
**Why:** Starting with a short passage makes it easier to check the results against your own reading.  
**Validate:** Your passage appears in the center of the page.

### Step 3 – Run Key Phrase Extraction  
**What:** Select **Extract key phrases** at the top of the page and run it.  
**Why:** Identifying key phrases highlights recurring concepts and themes in qualitative data.  
**Validate:** The results list the main phrases in your text.

### Step 4 – Extract Named Entities  
**What:** Select **Extract Named Entities** and run it to identify people, organizations, locations, and key terms in your text.  
**Why:** Entity extraction allows researchers to quantify who and what is mentioned in documents.  
**Validate:** Each entity shows its type, and **Details** lists its category and confidence.

### Step 5 – Analyze Sentiment  
**What:** Select **Analyze sentiment** and run it on the same passage.  
**Why:** This evaluates tone—positive, negative, or neutral—across sentences or sections.  
**Validate:** The results show positive, neutral, or negative sentiment with confidence scores.

### Step 6 – Record Results in Excel  
**What:** Copy the results into a spreadsheet with columns for `Text`, `KeyPhrases`, `Entities`, and `Sentiment`. Repeat Steps 2–5 for a few more passages. Then use Copilot in Excel to summarize the table.  
**Why:** A table lets you compare passages and add your own interpretation next to the AI’s.  
**Validate:** Each row holds one passage and its results.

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
- **Can’t find the Language Playground?** Try turning the **New Foundry** switch off. Some tools are still in the older version of the portal.  
- **Empty output?** Remove formatting artifacts (e.g., quotation marks or unusual line breaks).  
- **Power BI import failure?** Save your Excel file in OneDrive before connecting to Power BI.  
- **Unexpected sentiment scores?** Check the confidence scores, then reread the sentence. Irony and quotations often confuse the tool.  

## Deliverable Checklist
- [ ] Analyzed text in the Language Playground.  
- [ ] Recorded results in Excel for review.  
- [ ] Created Power BI visualizations.  
- [ ] Reflected on findings and AI-human comparison in `/deliverables/REFLECTION.md`.  

© 2025 Ethan Watrall. Licensed under the MIT License.
