# SDS LocalAssist

[Try the English demo](https://sds-localassist.superior-dat-8053.chatgpt.site)

A browser-based prototype for finding and checking passages in English documents. All document processing happens locally. No dependencies, API key, account, or build step are required.

## Run offline

Download the repository, unzip it, and open index.html in a modern browser. The hosted version also includes a Save offline button. The saved page starts with fictional sample data and excludes your documents.

## Verify the demo

1. Click the suggested question. The first result should mention photo ID and proof of address.
2. Click Source 3 to highlight the original sentence.
3. Ask about volcanoes. The sample should return no matching evidence.
4. Paste your own text or open a UTF-8 .txt or .md file up to 200 KB. Click Summarize to see up to three key sentences.
5. Clear the document to remove the visible text and matches.

## Implementation and scope

index.html contains all HTML, CSS and JavaScript. The search ranks sentences by shared words weighted by document frequency and sentence length. The extractive summary favors recurring terms and earlier passages. This prototype quotes original sentences. It does not run a language model, translate, parse PDFs or verify claims. Check the cited text before relying on a result.
