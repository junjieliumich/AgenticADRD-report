# Participant-flow output contract

Save `report.html` and `report.json` in the working directory. This contract
specifies serialization; the shared prompt defines the assessment rules.

The HTML must contain the same JSON in a
`<script id="report-data" type="application/json">` element and offer it as a
download. Embed rendered diagrams as SVG; load no external scripts or styles.
Include Mermaid source alongside the rendered diagram for reproducibility.

The JSON object contains `paper_id`, `source_scope`, `reviewed_sources` (source
IDs and reviewed page/paragraph ranges), and a nonempty `experiments` array.
Each experiment contains:

- `experiment_id`, `name`, and `mermaid`;
- `arms`: an array of unique arm names, or null when arm enumeration is unclear;
- `blocks`: one record per displayed block, with `block_id`, `type`
  (`eligibility`, `randomized`, `allocation`, `follow_up`, `analysis`, or
  `exclusions_before_randomization`), `arm` (null for shared blocks),
  `complete` (boolean), `fields`, and `evidence`;
- each field records its name, value or status, and missing information;
- each evidence entry records `source_id`, exact `quote`, and `locator`;
- `completion`: `numerator`, `denominator`, `percentage`, and `missing_fields`.

Use null for all three completion numbers when arm enumeration is unclear.
Otherwise the denominator is 2 + 3 × number of arms. Optional exclusions do not
contribute to the numerator. Link every rendered block to its evidence row.
Completeness is determined by the required fields in the prompt, not by the
presence of an evidence entry alone.
