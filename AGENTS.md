# Premise

- This porject is an knowledge base designed to be interacted to with an Obsidian app.
- Knowledge is organized as a set of .md files categorized in folders.
- Folders that start with _ are considered a "system" folder designed as a folder for meta data and process org rather then actual knowledge content. 
- There is a _raw folder that will contain raw unpocessed input data. Content of this folder should not be altered and considered read only,
- There is a _knowledge folder that contains all the output knowledge base.
- There is a _assets folder that that will contain any work output other then knowledge, e.g. generated demos, html files, reports, etc
- Brainstorming is an interactive process between human and an agent, changes made by brainstorms must be explicitly commited as change by human's prompt, when considered ready.
- Use Obsidian links to make a references to detailed explanations
- Track Dictionary for terms
- Use tables in rare occasions, only were purely necessaty. Prefer text sections with headings instead so they can be referenced with a link.
- Prefer to not create links inside tables to minimize syntax collisions
- Use d2 declarative diagramming language for infographics and various UML diagrams  

# Hard Requirements

- always include AGENTS.md into context
- check each instruction against hard requirements
- double check each prompt result against AGENTS.md
- _raw folder and all nested content is read-only
- AGENTS.md is read-only
- write git operations (commit/push/etc) are prohibited
