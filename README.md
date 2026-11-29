📊 Fitch Annual Report Segment Extractor

An AI-powered n8n workflow that extracts business-segment revenue from long, messy company annual reports and avoids made-up numbers.

🏆 Winning final project, Chicago Tech Circle Data + AI program (team project)

Tools: n8n · Google Gemini · JavaScript · PDF text extraction · keyword filtering · Excel / CSV / PDF output

🎥 Demo Video

Watch the demo

Click the image to watch a walkthrough of the workflow running on a real annual report, with voiceover.

1. Overview: The Problem

Financial analysts often need to know how much revenue each business segment of a company brings in (for example, "Cloud Services" vs. "Hardware"). That data is buried inside annual reports that run for hundreds of pages, and every company formats them differently. Finding and copying these numbers by hand is slow and easy to get wrong.

Our goal was to build a workflow where an analyst uploads a report and gets back a clean table of segment revenue, without the AI hallucinating numbers when the report is unclear.

2. How It Works
PDF
CSV / XLSX / XLS
usable_business_segments
geography_only / irrelevant
ambiguous_needs_review
📝 User submits formfile + scope + outputformat
Normalize intakerun ID, timestamp, file type
Route by file type
Extract PDF text
Read spreadsheet
Find candidate sectionskeyword filtering
Gemini classifies document
Extract segment revenuedata
Stop: no segment data
🙋 Flag for human review
Generate outputExcel / CSV / PDF summary

Diagram of the full pipeline, from upload to final output.

Step by step:

Submit the form. The user uploads a document and picks the extraction scope and output format.
Normalize the input. The workflow creates a run ID, saves the submission time, checks the file type and stores the analyst's instructions, so every run starts from clean, consistent input.
Route by file type. PDFs, CSVs, XLSX and XLS files are each sent down the correct path.
Extract PDF text. For PDFs, the raw text is pulled out of the document.
Find candidate sections. Instead of sending the whole report to the AI, the workflow searches for keywords such as "operating segments," "segment revenue," "net sales" and "reportable segments." This keeps the AI focused on the parts that matter.
Classify the document. Gemini labels the sections as one of: usable_business_segments, geography_only, irrelevant or ambiguous_needs_review.
Extract the data. For usable documents, the AI pulls out the segment name, revenue value, currency, scale (millions or billions), time period, source reference and a supporting snippet from the original text.
Generate the output. The workflow creates an Excel file, CSV or PDF summary, with a preview of the results.

n8n workflow The full workflow in the n8n editor.

Final output Example output: extracted segment names, revenue, currency, scale and reporting period.

Final output 2 Second example of the workflow's output: EDIT THIS CAPTION to describe what this picture shows.

3. Challenges & How We Solved Them

🔑 API access issues: switching from OpenAI to Gemini We originally planned to use OpenAI, but ran into API key and access problems that blocked our progress. Instead of stopping, we switched the workflow to the Gemini model and kept building. This taught me to design workflows so the AI model can be swapped out without rebuilding everything.

🤥 Hallucinations on unclear documents During testing, some reports had irrelevant or ambiguous information (for example, revenue broken down only by country, not by business segment). The AI would sometimes "guess" and produce wrong numbers. We fixed this by adding a classification step before extraction, so the workflow only extracts from documents that actually contain segment data.

🙋 Adding a human in the loop For documents the AI isn't sure about, the workflow now flags the result for human review instead of guessing. In finance, a wrong number is worse than no number, so this was one of our most important design decisions.

📄 Huge, inconsistent reports Sending entire reports to the AI was slow and confusing for the model. Keyword-based filtering narrowed the input down to the relevant sections, which made extraction faster and more accurate.

4. My Role

My responsibility was improving the reliability of the system, so that it extracted only relevant segment data and avoided wrong outputs. I also tested the workflow on annual reports from many different companies to find where it broke, and I helped keep the workflow running when we hit technical issues like the API access problem. I presented the final workflow at our team's winning final presentation.

5. Results
✅ Reliably extracts segment revenue data from reports with very different formats
✅ Classification and human review greatly reduced incorrect outputs and made the results trustworthy
✅ Supports PDF, CSV, XLSX and XLS input, and Excel, CSV or PDF output
🏆 Won the final project competition at Chicago Tech Circle; attending companies praised the presentation
⏱ Gives analysts a scalable way to save hours of manual copying while keeping the numbers accurate
6. What I Learned
How to design AI workflows that fail safely instead of confidently giving wrong answers
Prompt design and structured outputs for classification and extraction with Gemini
Routing, data normalization and multi-format file handling in n8n
Adapting quickly when a tool or API stops working

Team project. Built with my teammates in the Chicago Tech Circle Data + AI program.
