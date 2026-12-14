---
name: create-adr
description: Create the next numbered architecture decision record (ADR) outline from a high-level topic, with prompts for the author to complete.
---

# Draft an architecture decision record

1. Use the user's high-level description to identify the topic. Ask for a brief
   description only if the topic is missing. Derive a short, neutral title that
   names the issue without implying a chosen solution.
2. In the repository root, find the highest numeric prefix among existing ADR
   Markdown filenames in `docs/adr/`, including superseded records, and add one.
   Start at `0001` if there are no numbered records. Format the number with at
   least four digits and derive a lowercase, hyphen-separated slug from the title.
3. Create `docs/adr/NNNN-title-slug.md` using [the ADR template](adr-template.md)
   in this skill directory. Replace the number and title in the H1. Check again
   if another ADR took that number before you wrote the file. Creating an
   outline does not change the status of any existing record.
4. Replace the bracketed text with short, topic-specific placeholder paragraphs.
   Frame open points as questions the author can answer. Use only facts supplied
   by the user. Leave the choice and its trade-offs for the author to define.
   Report the new file path.

Based on [Michael Nygard's decision record template](http://thinkrelevance.com/blog/2011/11/15/documenting-architecture-decisions).
