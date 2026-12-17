# WeedTree — Project Specification

This document contains only new requirements confirmed from 17 December 2026 onwards, or older requirements explicitly requested for inclusion. Do not reconstruct earlier requirements from code, past conversations, or assumptions.

## Baseline and scope

- The source baseline began with `weedtree-main.zip` supplied on 17 December 2026; continue from the delivered multi-strain comparison implementation. The user identifies v5.2.003 as the preceding baseline; this release is v5.2.006. Preserve unaffected behaviour.
- The lineage database supplied as `Pasted text(2).txt` on 17 December 2026 may be used as reference data for checking changes.
- Leave `test.html` untouched; do not create automated tests at this stage.
- Defer backup work until separately requested.

## Development practice

- Apply the current Dev Project rules, including investigation before changes, proportionate validation, and delta-only release ZIPs.
- Record only new confirmed requirements or items explicitly directed to be added to this document. Do not backfill historical requirements.

## Compare mode — multiple selected strains

- Extend Compare mode to an unlimited number of selected strains while preserving its existing two-strain starting workflow: enter Compare, choose a first strain, choose a second, zoom to their combined lineage, and open the comparison panel.
- After two strains are selected, display a ribbon-style **Add another strain to compare** button below the strain data columns and above the existing links in the comparison panel. Its action uses the existing instruction, search, and selection flow. Each additional selection immediately expands the chart comparison and adds a column to the panel.
- Do not include a selected-strains list in the search dropdown. Put an individual remove control in each strain column's title row instead. Removing a strain updates the comparison; with one remaining, return to the pending second-strain state.
- Preserve existing strain, alternative-name, and NZ medical product searches when choosing the second or any additional comparison strain. Show matching products, including those associated with the strain's variants, in search results.
- Display NZ medical cannabis product names directly in each comparison column, as in single-strain mode, rather than behind a separate show-products link.
- Retain the current comparison panel presentation by adding a column for each selected strain; the panel expands to the left. On mobile, allow horizontal scrolling of the columns.
- Keep displaying existing family-relationship information; review its presentation separately after practical use.
- In Compare mode show the full ancestral lineage of every selected strain. The selected strains themselves are fully visible. Every strain present in more than one selected lineage is fully visible. Any strain on a direct ancestral path between a selected strain and a shared strain is fully visible, even if it is in only one selected lineage. Strains in the selected ancestral lineages that meet none of those conditions are shown at 50% visibility. Apply the same path emphasis to lineage links, while retaining the existing appearance of unrelated strains and links. This rule applies starting with two selected strains.
- Preserve existing contribution thresholds for this iteration. Do not redesign the report, change its underlying ancestry weighting, or introduce similarity scoring.
- Leave link-sharing design unchanged pending a separate decision.

## Compare-mode display refinements (v5.2.004)

- Place an easily searchable version declaration near the top of the application source code, and update it on each release.
- Show non-highlighted nodes and links within selected ancestral lineages at 30% opacity rather than 50%; ensure the dimming actually renders. Keep unrelated background appearance unchanged.
- Highlight links traversed by all selected strains in pink, restoring the existing shared-link accent; retain full visibility of connecting paths to shared ancestors.
- When hovering over a node during an active comparison, highlight only ancestry and links belonging to the combined selected lineages. Do not pick up unrelated background branches.

## Compare-mode refinements (v5.2.005)

- Let the comparison panel expand leftward to accommodate selected strain columns, limited by available screen width. Preserve horizontal column scrolling on small screens.
- For comparisons of more than two strains, show only relationship descriptions that apply to the entire selected group, rather than a separate description for every pair. Retain the existing two-strain descriptions.
- Once two strains are selected, clicking or keyboard-activating chart nodes must not add or remove strains. Additional strains must be selected through search opened from the **Add another strain to compare** button; removal remains in the comparison column title.
- Ensure non-highlighted nodes and links within the selected ancestral lineages render at 30% opacity; shared nodes and the paths connecting them to selected strains remain fully visible.
- Retain the currently agreed 20% contribution threshold for the comparison panel; chart highlighting remains independent of that panel filter.

## Compare-mode highlighting correction (v5.2.006)

- Highlight the explicitly selected strains and ancestors shared by two or more selected ancestral lineages at 100%. Exclusive ancestors and their exclusive links are 30%, even if they lead further back to a shared ancestor. This fixes the Las Vegas–Gelato case: San Fernando Valley OG Kush is exclusive to Las Vegas and must be dimmed.
- Shared links (traversed by two or more selected strains) stay fully visible; a link traversed by every selected strain is pink. Retain all lineage nodes, unaffected unrelated background treatment, and the report's existing contribution thresholds.
- The earlier description of full-opacity connecting paths conflicts with the explicitly confirmed San Fernando Valley OG Kush example. The intended definition of additional connecting-path exceptions remains unresolved; do not infer any from general ancestry.
