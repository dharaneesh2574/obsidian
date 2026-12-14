# Obsidian vault guide

Use this guide when creating or finding notes in this vault. All paths are relative to the vault root. Preserve the spelling and capitalization of existing folders.

## Where notes belong

| Path | Use it for |
| --- | --- |
| `Daily/` | Day-to-day reminders, tasks, and journal entries. Add to `Daily/Tasks.md` or `Daily/Remember.md` when the entry belongs in an existing list. |
| `Ideas/` | Brainstorms and possibilities to explore, such as early project ideas or research leads. |
| `Ideas/Books/` | Reading lists, recommendations, and books to check out. Add to an existing list when the category fits. |
| `Books/` | Book files and other source material for the book library. Use the existing categories `Books/Political/`, `Books/Productivity/`, and `Books/Self-Help/` where they fit. |
| `Notes/` | General reference notes. Prefer a project or learning folder whenever one fits. |
| `Notes/Trench/` | Trench-specific material, such as infrastructure briefings, design decisions, and project planning. |
| `Notes/Trench/GKE/` | Trench’s GKE study notes, including workload scheduling, StatefulSets, networking, operations, and node pools. Link relevant notes from the GKE overview. |
| `Notes/y-cipher/` | Y-cipher-specific material, such as operating costs and research collected for the project. |
| `Notes/learnings/` | Standalone study notes, tutorials, book takeaways, and general explanations. Put standalone system design notes directly in `Notes/learnings/System-Design/` when neither of its subfolders fits. |
| `Notes/learnings/Interview Prep/` | Interview questions and answers, practice exercises, and revision notes prepared for interviews. |
| `Notes/learnings/System-Design/Concepts/` | Reusable system design concepts, patterns, and trade-offs, such as `Idempotency.md`. |
| `Notes/learnings/System-Design/Usecases/` | Case studies of how a named system or organization solves a specific design problem, such as `Stripe - Safe API Retries with Idempotency Keys.md`. |

## How to choose a destination

1. Follow any destination the user specifies. Otherwise, look at the note’s purpose and read nearby notes when the destination is unclear. Search for an existing note on the same subject before creating one.
2. File work for a specific project in that project’s folder. File material written for interview practice under `Interview Prep/` even if it covers system design. For standalone system design notes, use `Concepts/` for an explanation that applies across systems and `Usecases/` when a specific implementation is the main subject.
3. When a note fits several folders, keep one copy in the folder that best matches its primary use. Link related notes with Obsidian wikilinks such as `[[Idempotency]]`. Use a path-qualified wikilink when titles collide.
4. Use the closest existing folder for one-off topics. Keep routine additions inside the folder structure above. Leave existing notes in place unless the task calls for a move. If you move or rename a note, update links and embeds that refer to it.
