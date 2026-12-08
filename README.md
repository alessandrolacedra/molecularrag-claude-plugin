# MolecularRAG

Work from your own books and documents in Claude. MolecularRAG reads the PDF and EPUB files you add at
[molecularrag.com](https://molecularrag.com), with their figures, tables and printed pages, and this
plugin teaches Claude how to use them for whatever you are doing (looking things up,
studying, teaching, writing, building something from a book): which tool fits a question,
a passage, a figure, a table, an artifact, an exam or a new book, and how to cite the
printed page.

## Use it

In Claude Code: `/plugin install molecularrag --marketplace alessandrolacedra/molecularrag-claude-plugin`.

1. Install the plugin, open its **Connectors** tab and connect MolecularRAG. You sign in to
   your MolecularRAG account; the connector reads only the books on that account.
2. Ask about one of your books: "What does chapter 3 of my biology book say about
   membrane transport?", "Show me the figure on the sodium pump", "Quiz me on part 2 of my
   exam", "Make slides from chapter 5", "Turn the tables of chapter 2 into a checklist".
3. To add a book, ask Claude to add it: it gives you a link where you pick the file on your
   device. That page shows the price before anything is added.

## What it contains

- `skills/study-from-books/SKILL.md`: the guide Claude reads when you ask about your books.
- `.mcp.json`: the MolecularRAG connector, `https://molecularrag.com/mcp/directory`, the same address as the
  MolecularRAG listing in the connectors directory.

It runs no code on your computer and stores nothing itself.

## Data

The plugin itself sends nothing. When you use it, Claude calls the MolecularRAG connector at
`https://molecularrag.com/mcp/directory` with what each request needs: the name of the book, your question or the
words searched, the pages or figures asked for. MolecularRAG answers from your own books
only. See the privacy policy at https://molecularrag.com/privacy.
