There are other tools, projects and products for metadata extraction. This page lists a few of them that we are aware of.

# Open source

## AutoMeta

From the [GitHub README](https://github.com/lamps-lab/AutoMeta):

> AutoMeta is a metadata extractor tool for scanned Electronic Theses and Dissertations (ETDs). It has been built to extract seven metadata fields from the cover page of scanned ETDs. These fields are: Title, Author, Advisor, University, Degree, Program, and Year. It utilize learning based model such as CRF model with text-based and visual-based features.

More details including publications in [issue #55](https://github.com/NatLibFi/BIBRA/issues/55). Repository not updated since early 2023.

## Meteor

Heuristic based metadata extraction tool, in production use at the National Library of Norway. [GitHub site](https://github.com/NationalLibraryOfNorway/meteor).

We integrated the GreyLitLM into Meteor in [our own fork](https://github.com/NatLibFi/meteor), before starting the development of BIBRA. The tool works well in a limited scope (reports from public sector institutions, in Norwegian or English) but the heuristics don't generalize to other types of publications very well. The metadata schema is limited to around 7 fields.

## Paratext

Toolkit developed at the National Library of Scotland. [GitHub project](https://github.com/nls-lst/paratext)

> Modular, end-to-end metadata extraction from digitised library & archive collections with a multimodal model. Includes a web UI for subject matter experts to review outputs and iterate on prompts & schema.

Seems to focus a lot on evaluation and review of the extracted metadata by subject experts, not so much (yet?) on deploying into real world workflows. The author keeps a blog at https://lentil.party/ with many posts that relate to Paratext and other AI metadata topics.

# Internal

## AutoCat

AutoCat is a metadata extraction developed at the National Library of Luxembourg (BnL). Here are some resources that mention it:

* Fantastic Futures 2025 talk: Autocat Cataloguing Assistant - Yves Maurer - [12:25](https://www.youtube.com/watch?v=zp58JtmDcuA&t=745s&pp=0gcJCWMAwfN6Pr3D)
* [BnL annual report 2025](https://bnl.public.lu/dam-assets/publications/rapports/2025-rapport-annuel-en.pdf)

# Proprietary / commercial

## Alma Metadata Assistant

Integrated into the Alma cataloguing UI (Metadata Editor). [More details](https://knowledge.exlibrisgroup.com/Alma/Product_Documentation/010Alma_Online_Help_(English)/Metadata_Management/005Introduction_to_Metadata_Management/The_AI_Metadata_Assistant_in_the_Metadata_Editor)

> The AI Metadata Assistant uses a Large Language Model generative AI to process information about a library resource, and suggest relevant metadata to the cataloger to help make the cataloging process quicker and more efficient. The cataloger can then review the suggested data and accept, correct or dismiss it, as well as add more complex, expert metadata and library-specific metadata.

## MARC AI

[MARC AI](https://marcai.cloud/) is a cloud service for producing MARC records.

> MARC AI turns whatever describes a book — a photo of its cover, a PDF, a pasted title page, a spreadsheet row — into a complete, standards-compliant MARC21 or UNIMARC record: authorized headings, classification, coded fields, ISBD punctuation. You review, edit, approve, and export to your library system.
>
> It does the same for your repository: deposit a PDF and MARC AI writes its Dublin Core description — every field the document supports, abstracts in every language it prints — for you to review, approve, and let your repository harvest over OAI-PMH, files included.