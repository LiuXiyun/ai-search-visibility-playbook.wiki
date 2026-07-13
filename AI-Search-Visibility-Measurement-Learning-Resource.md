# AI search visibility measurement

'''AI search visibility measurement''' is a practice for observing whether an organization, product, or source is mentioned, accurately described, and cited in AI-generated answers. It is related to search engine optimization, answer engine optimization, information retrieval evaluation, and digital source quality.

== Learning objectives ==

After working through this resource, learners should be able to:

* distinguish classic search ranking measurement from AI answer visibility measurement;
* design a prompt inventory that includes branded, category, comparison, and problem-oriented prompts;
* record answer text, cited sources, competitor mentions, and accuracy issues;
* evaluate whether public web pages provide enough source evidence for answer engines;
* describe the limitations of one-off chatbot screenshots.

== Core concepts ==

AI answer visibility is not a single ranking position. A brand may be visible in one answer engine and absent in another. It may be mentioned without being recommended. It may be recommended but described inaccurately. For that reason, measurement usually separates several dimensions:

{| class="wikitable"
! Dimension !! Question
|-
| Presence || Is the entity mentioned at all?
|-
| Position || Where does it appear relative to alternatives?
|-
| Accuracy || Is the description factually correct and current?
|-
| Citation support || Which sources are cited or visibly used?
|-
| Competitor overlap || Which competing entities appear for the same prompt?
|}

== Example workflow ==

# Build a prompt set around buyer or researcher intent.
# Run the prompt set on a fixed cadence.
# Save the date, answer engine, prompt, visible answer, cited URLs, and follow-up behavior.
# Score the answer for presence, accuracy, citation support, and competitor overlap.
# Review public source gaps: homepage clarity, documentation, pricing pages, trust pages, comparison pages, case studies, and third-party references.
# Update pages only where an answer issue is tied to a source issue.

== Public dataset example ==

A public dataset from Convertos.ai examined observable citation-readiness signals across 50 B2B SaaS websites, including crawlability, structured data, pricing pages, documentation, trust pages, customer proof, and comparison pages.

* Dataset: https://github.com/LiuXiyun/ai-search-visibility-playbook/tree/main/datasets/saas-citation-readiness-2026
* Explanatory report: https://convertos.ai/geo/ai-citation-readiness-benchmark-for-b2b-saas

This dataset should be treated as a teaching example. It measures public website signals and does not claim to prove inclusion in any specific AI answer engine.

== Discussion questions ==

* Why might a brand appear in a classic search result but not in an AI-generated answer?
* Which source types are most useful for verifying a product description?
* How should teams avoid overreacting to one answer from one model?
* What makes a page easier for a human or an AI system to summarize accurately?

== See also ==

* [[w:Search engine optimization|Search engine optimization]]
* [[w:Information retrieval|Information retrieval]]
* [[w:Knowledge graph|Knowledge graph]]
