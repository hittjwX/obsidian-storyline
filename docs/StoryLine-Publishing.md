# How To Publish Your Manuscript In StoryLine

## Objective

With this guide you will be able to go from a StoryLine export into a book manuscript suitable for your literary agent, printer, or publisher with the least friction. (A book manuscript format, not a finished direct to consumer book layout.)

## Overview

- The [Obsidian StoryLine plug-in](https://community.obsidian.md/plugins/storyline) offers a modern, offline workspace where your plot grid, worldbuilding, and draft sty connected in real time.
- Similar functionality is available as a stand alone application [StoryLine Scribe](https://storylinescribe.com/), which can read writing created in the Obsidian StoryLine plug-in.
- The purpose of this document is to help you go from writing to publishing your manuscript. These formats are foundational for print on demand, digital publishing, or ePub conversion.
- You will publish your manscript when sending it for review, submitting it to a publisher, or to ciculate for editing. StoryLine focuses on the structure, craft, and workflow of your writing primarily.

## Book Manuscript Format

- The majority of authors never publish. Most don't even product a manuscript they can sit down with a cup of tea to read away from the computer. This guide solves that with StoryLine.
- Book manuscript format is a clean, readable layout used when submitting a draft to agents, editors, or publishers. Your literary agent or publisher may have a specific submission guideline.
- Commonly uses 12-point Times New Roman, double-spaced text, 1-inch margins, indented paragraphs, page numbers, and a title page; follow the recipient’s specific submission guidelines.
- A book manuscript format is suitable to deliver to book designer, or in the case of a movie script, a producer. In some cases a book manuscript is suitable for print on demand services, however, is not a book layout.
- StoryLine solves a problem that majority of writers face. Getting your writing in front of decision makers that facilitate becoming a published author. 
  - A finished manuscript is a common denominator to success in literary, non-fiction, technical, and academic writing.

## Compatibility With Distribution

StoryLine can create simple PDF, Markdown, Microsoft, and HTML exports. When publishing your Manuscript choose `Content` type "Manuscript (scene text order)" from export window. If in doubt, give a Microsoft Word document to your publisher or literary agent.

- If you already publish with [Pandoc](https://pandoc.org/MANUAL.html), export first to Markdown. Add your Pandoc specific front matter to the exported file. Compile on the command line. 
- If you already publish with [Lightning Source](https://www.lightningsourceus.com/) print-on-demand. Export from StoryLine as Microsoft Word. Format then export to PDF. Open in Adobe PDF to add cover properly sized spine for the number of pages. https://www.ingramcontent.com/publishers-page/print-on-demand-faqs 
- TBD, Amazon Kindle Direct Publishing (KDP), https://kdp.amazon.com/en_US/help/topic/G202172740
- TBD, IngramSpark, https://www.ingramspark.com/hubfs/downloads/file-creation-guide.pdf
- TBD, [LuLu](https://www.lulu.com/) print-on-demand books. https://www.lulu.com/publishing-toolkit/

Exports from StoryLine are formatted on Letter sized paper. Courier font, simple headings and formatting. Manuscripts are submitted to literary agents, published for reading groups, and to send to editors.

The PDF created above can be printed at a local printshop, your own laser printer, or be used to obtain a proof through one of the platforms mentioned. The objective is to have a recognizable book manuscript, not a finished book layout.

A formatted book manuscript saves you money in proofreading, editing, and with submissions. If you over format your manuscript it will cost a lot of time and effort in the design of your book.

If you want a more polished format, use a Markdown or HTML export with a third-party book formatting tool, or use [StoryLine Scribe](https://storylinescribe.com/). StoryLine Scribe gives you control over formatting.

## Structure Your Writing

For your manuscript to layout in a meaningful way Markdown formatting in StoryLine is important.

StoryLine Navigator and Kanban doesn't show hiearchy in your writing. Each card is scene based.

- Use `#` for scenes that represent Act headings.
- Use `##` in your scene for Chapter headings.
- Use `###` for Sections within a Chapter.

The scene order is determined by `Sequence` which is available by dragging and dropping Kanban cards. Or edit directly by clicking on the card.

All regular Markdown gets rendered in previews. LaTeX and Mermaid doesn't preview but can be rendered using Pandoc.

## Writing Best Practices

- Do not rename files outside the Obsidian Storyline plugin. Obsidian doesn't always update links, especially not those in `.json` or control files.
- When using wikilink references, use them primarily in notes rather than the body of your manuscript. Wikilinks in your manuscript will not render into a meaningful link.
  - If you need a URL link, use Markdown `[text](https://domain.tld/)` to render into clickable link in export.
- When doing bulk search and replace of text, best practice is to modify one scene at a time, or make change in Obisidan to avoid damaging YAML front matter.
  - StoryLine uses the front matter to reference to payoff and supporting notes. Changing of a filename outside of Obsidian or StoryLine may cause a file to become unlinked.

- If you use sections with specific `#` Markdown, then when you Export project deselect "Include scene titles". 
  - You'll get a cleaner export, more control over part, chapter, and second titles, while still using short titles for scenes.

## Reference

- Purdue University. (Last accessed 2026, December 18) Manuscript Formatting ASA Style. https://owl.purdue.edu/owl/research_and_citation/asa_style/
- The University of Chicago Press. (Last accessed 2026, December 18) Manuscript Preparation Guidelines. https://press.uchicago.edu/resource/emsguide.html
- How to Format a Book Manuscript. https://www.masterclass.com/articles/how-to-format-a-book-manuscript
