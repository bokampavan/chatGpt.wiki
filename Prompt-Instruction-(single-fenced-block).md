# Assistant Prompt Instruction — Single-Fenced Markdown Block

Add the following instruction to your prompts so the assistant always outputs one single fenced Markdown block (no nested fences):

Please produce the entire README section inside one single fenced Markdown block only. Use &#96;&#96;&#96;markdown as the outer fence and do NOT use any nested triple-backticks inside. If you need to show code, indent code lines by 4 spaces (do not open another &#96;&#96;&#96; block). Do not output anything outside the single fenced block.

Below are three ready-to-paste prompt templates that already include the instruction above. Copy whichever fits your workflow.

Minimal / direct
    Please produce the entire README section inside one single fenced Markdown block only. Use &#96;&#96;&#96;markdown as the outer fence and do NOT use any nested triple-backticks inside. If you need to show code, indent code lines by 4 spaces (do not open another &#96;&#96;&#96; block). Do not output anything outside the single fenced block.

Explicit / strict (recommended)
    Generate a README-ready Markdown section wrapped entirely inside a single fenced block using &#96;&#96;&#96;markdown at the start and &#96;&#96;&#96; at the end.
    Rules:
    - No text before or after the outer fence.
    - Do NOT use nested triple-backticks anywhere.
    - For inline or multi-line code examples, use 4-space indentation so no additional fences are necessary.
    - Include headings, explanation, and code examples inside that single block only.
    Output only the single fenced Markdown block.

Full example prompt (paste this and add your content request)
    I want a README section explaining Redis Pipeline + Transaction (Jedis). Output must be exactly one fenced block using &#96;&#96;&#96;markdown and nothing else. Do NOT nest triple-backticks. For Java code, indent each code line by 4 spaces (no internal &#96;&#96;&#96;java blocks). Include headings, step-by-step explanation, summary and a tip — all inside the single fenced block. Output only the fenced block.

---

Notes:
- The triple-backtick sequence is represented above as the HTML-encoded form (&#96;&#96;&#96;) so it can be safely included inside an outer fenced block without creating nested fences.
- If you prefer the assistant to produce normal fenced code blocks (for syntax highlighting) instead of a single outer block, remove the single-block requirement from the prompt and request normal inner fenced blocks explicitly.
