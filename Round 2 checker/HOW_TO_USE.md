# How to use the Round 2 Verify skill (for teammates)

No coding needed. You only need an AI chat that can **search the web** (Claude, ChatGPT, Gemini...). Turn web search on first. Without it the AI cannot check the facts.

## Option A: Install it as a skill (Claude)

1. Download this whole folder (`round-2-verify-construction-project-hunt`).
2. In Claude, go to Settings > Capabilities > Skills and upload the folder (zip it first if asked).
3. Start a new chat with web search on.
4. Upload your **filled Excel workbook** and **filled Word report**.
5. Say: `Verify my Round 2 files.`

## Option B: No install (any AI)

1. Start a new chat with web search on.
2. Upload `SKILL.md` from this folder, plus your **filled Excel workbook** and **filled Word report**.
3. Paste this message:

```
Follow the attached SKILL.md step by step to verify my Construction Project Hunt
Round 2 workbook and report. Search the web and check every key fact on at least
two independent sources. Check the rules and the structure. Do not change my
files; give me a list of problems with the sheet and cell, the evidence, and the
fix. Finish with a verdict: ready, ready after fixes, or not ready.
```

## What you get back

A short list in 3 groups: **Must fix**, **Should fix**, **Nice to have**. Each item says where the problem is, what is wrong, the source, and the fix. Then a verdict.

## Tips

- Run it when your files are nearly finished, not on a blank template.
- Fix the problems, then run it again until there are no errors.
- Open the important source links yourself. The AI cannot open some PDFs or login pages and will tell you which ones.
- The final files must be **fully English**.
- Keep your own copy of the files. The AI only reports problems and does not edit them unless you ask.
