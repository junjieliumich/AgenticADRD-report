Act as an independent reviewer of experimental reporting. For each experiment in the supplied paper, draw a participant-flow diagram and report what percentage of its required blocks can be completed from the published main article and supplied supplementary materials. Apply the same evidentiary standard to every experiment.

## Paper

[Insert the article citation and supplied article and supplementary files here.]

## Source restriction

Use the published main article and supplied appendices and supplementary materials, including their tables, figures, table notes, figure notes, and footnotes. Do not consult preregistrations, registries, replication files, code, or external references. A pointer to excluded material does not supply the missing information. Use the diagram structure below as your template.

## Diagram structure

Draw the diagram in Mermaid. Start with eligibility, then show the total randomized. From there, draw one branch per randomized arm identified in the supplied sources. Use the article’s arm names and label the units counted when they differ across stages.

| Block | Information to enter |
|---|---|
| Eligibility | Eligibility criteria. The number assessed for eligibility is optional. |
| Exclusions before randomization | Optional side branch from eligibility. Each field is optional: number excluded, number not meeting inclusion criteria, number declining to participate, and number excluded for other reasons. |
| Randomized | Total number randomized. |
| Allocation, per arm | Number allocated to the intervention and number who received the allocated intervention. |
| Follow-up, per arm | Number lost to follow-up for the primary outcome and the reasons if any losses occurred. |
| Analysis, per arm | Number analyzed for the primary outcome, number excluded from analysis, and the reasons if any exclusions occurred. |

## Evidence for each block

Provide an evidence table with one row per displayed block, including the arm where applicable. For every populated field, give a short **exact quotation or verbatim table or figure entry** that directly supports it. Identify the source document for each quotation or entry. Include the one-based PDF page number when available, the printed page number where shown, and the relevant section, table, figure, note, or footnote. Include any row and column labels needed to interpret a table entry. Treat prose, tables, figures, and notes as equally valid evidence.

Mark a required field **Not reported** when the main article and supplied supplementary materials supply no supporting evidence. State exactly what is missing and identify the source documents, pages, and displays reviewed. Mark ambiguous or conflicting information **Unclear** and quote the relevant passages where available. If a block has no supporting passage, say so in its evidence row.

**Zero counts.** For example, enter **0** for the number lost to follow-up if the supplied sources say nobody was lost. If the supplied sources give no information about follow-up losses, enter **Not reported**.

**Counts shared across stages.** Use the same count in two blocks only when the supplied sources make clear that it applies to both. For example, if the supplied sources say 120 participants were randomized and all randomized participants were included in the primary analysis, enter **120** in both the randomization and analysis blocks. Cite the evidence that connects the two stages.

## Completion percentage

Calculate the percentage separately for each experiment. Divide the number of complete required blocks by the total number of required blocks and multiply by 100. A block is complete when every required field has direct support. Reasons are required when the supplied sources report a positive count of losses or analysis exclusions.

Count eligibility and randomization once per experiment. Count allocation, follow-up, and analysis separately for each arm. The optional eligibility count and the optional exclusions branch do not affect the score.

Report the numerator, denominator, and percentage, for example **6 of 8 required blocks complete (75%)**. Identify the fields that prevented full completion. If the number of randomized arms is unclear, show the supported portions of the diagram and explain why the percentage cannot be calculated.

## Required output

Save a self-contained HTML report that opens offline. Include the full paper title, a source-scope statement, and a prominent notice that the AI-generated review awaits human verification. Provide clear navigation between experiments and layouts suitable for desktop, mobile, and print.

For each experiment, include its diagram, evidence table, and completion summary. Embed the rendered Mermaid diagram so it displays offline, and link each diagram block to its evidence row.

Include a downloadable JSON file embedded in the HTML. Generate the diagrams, evidence tables, completion summaries, and JSON from the same underlying records.
