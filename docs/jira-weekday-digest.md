# Jira weekday digest — Tuesday 22 December 2026

Schedule: `CRON_TZ=Europe/Dublin 30 9 * * 1-5` (09:30 Europe/Dublin, Monday–Friday). Unchanged.

Unresolved issues for Colman O'Cathail. Assigned and reported are separate lists; an issue that is both stays in both. Updated dates are Europe/Dublin calendar dates.

Compared with Monday 21 December 2026. Assigned 19, reported 31, no overlap.

No assigned key entered or left. Reported gained BBR-7540. No reported key left.

LF-1232 moved from 00 New to To Do. Colman set that status on 21 December and said the team will try to recreate the Genbank export limit. Aaron Kurtz later noted that the plugin already has an adjustable output limit under Advanced Settings, and that Luma services may have their own limits. That note, with a screenshot, is why LF-1232's updated date is 22 December 2026. Priority stays Unscreened. Reporter stays Melanie Fujiwara.

BBR-7540 is the clone of that request. Colman filed it on 21 December as a BioBright Bug at P1: Critical, left it unassigned, and scoped it to recreate the GenBank export limit and, if the plugin owns the cap, let a user raise or disable it. Status is 00 New. Aaron Kurtz commented on 22 December that an adjustable limit may already address it and pointed at his note on LF-1232.

BBR-7300 is still 30 In Progress, P2: High, assigned to Aaron Kurtz. On 21 December he wrote that the optional Record ID column is built and tested. It is off by default. When it is set, each record's name and accession use that ID on every export format, and duplicate, over-long, unusual-character, and replaced-accession cases warn without blocking the export. He asked whether the label "Record ID Column" is right, and whether it should apply to every format or only GenPept.

BBR-7301 is still 00 New, P2: High, and unassigned. Colman rewrote the description of the XY Plot batch legend-rename story on 21 December. Status, priority, and assignee are unchanged.

No other issue changed status, priority, reporter, or assignee. No other updated date changed.

The newest reported update is BBR-7540 on 22 December 2026. The newest assigned update is LF-1232 on 22 December 2026.

Twelve assigned issues are To Do or 00 New. LF-1190, LF-1206, LF-1205, LF-1195, and LF-1130 are In Progress. LF-1138 is Stakeholder Review. LF-1081 is Customer Review. Five assigned issues are P2: High: LF-976, LF-1190, LF-1138, LF-1130, LF-1045.

BBR-7540 is P1: Critical. BBR-5277 is in 50 In Testing. BBR-7487 is in 34 Code Review. Reported issues in 30 In Progress: BBR-7378, BBR-7300, LP-19735, BBR-7509, BBR-7510, BBR-7178, BBR-7107, LP-19734, LP-19736, LP-19727, LP-18561. BBR-7181, BBR-7180, and BBR-7179 remain 99 Closed with an empty resolution. Twenty-six reported issues are unassigned.

## Assigned

| Key | Summary | Type | Status | Priority | Reporter | Updated |
| --- | --- | --- | --- | --- | --- | --- |
| LF-1232 | Request to increase Genbank file export limit | Enhancement | To Do | Unscreened | Melanie Fujiwara | 2026-12-22 |
| LF-1235 | Enhancements to Markdown viewer | Enhancement | 00 New | Unscreened | Tony Collins | 2026-12-18 |
| LF-1190 | Sigma Experiences plugin that creates a Luma ELN Work Item from a filtered Experience table | Enhancement | In Progress | P2: High | Kieran Barnes | 2026-12-18 |
| LF-1226 | Zoom in/out feature for 2D NMR plots/contour plots in Experience | Enhancement | To Do | P3: Medium | Kamlesh Bala | 2026-12-17 |
| LF-1195 | Sigma Experience plugin to display Base64 content with a mime type | Question | In Progress | Unscreened | Jo Lerpiniere | 2026-12-15 |
| LF-1138 | Luma - Fasta/Genbank File Export - Provide File Name | Enhancement | Stakeholder Review | P2: High | Stephanie Pate | 2026-12-15 |
| LF-1206 | XY Plot plugin: Allow users to hide x-axis and y-axis values (tick labels) | Enhancement | In Progress | P3: Medium | Graham Wadsworth | 2026-12-14 |
| LF-1205 | XY Plot plugin: Allow users to hide x-axis and y-axis titles | Enhancement | In Progress | P3: Medium | Graham Wadsworth | 2026-12-14 |
| LF-1099 | Inventory System Required | Enhancement | 00 New | Unscreened | Jeremy Major | 2026-12-14 |
| LF-1177 | Sigma Plugin Genpept file format | Enhancement | To Do | P3: Medium | Stephanie Pate | 2026-12-10 |
| LF-1204 | XY Plot plugin: Allow trellis titles to be positioned at the top of each trellis panel | Enhancement | To Do | P4: Low | Graham Wadsworth | 2026-12-10 |
| LF-1146 | Radar Plot for Sigma via Plugin | Enhancement | To Do | P3: Medium | Kelly Harrington | 2026-12-09 |
| LF-976 | XY Plugin Feedback: Ability to batch apply colour assignments to multiple plugins at once | Enhancement | To Do | P2: High | Simran Kundra | 2026-11-25 |
| LF-1097 | Can plugins inherit "Theme" colors | Question | To Do | P4: Low | Michael Fritz | 2026-11-19 |
| LF-1081 | Multiplot Plugin Feedback: Can null data not be plotted as 0 - this is scientifically incorrect | Enhancement | Customer Review | P3: Medium | Simran Kundra | 2026-11-19 |
| LF-1130 | Gantt Charts in Sigma Experiences | Question | In Progress | P2: High | James Burkinshaw | 2026-11-19 |
| LF-975 | XY Plugin Feedback: Ability to batch rename legends to business specific terms | Enhancement | To Do | P3: Medium | Simran Kundra | 2026-11-09 |
| LF-1166 | Plugin for multiple file upload | Enhancement | 00 New | Unscreened | Stephanie Pate | 2026-11-04 |
| LF-1045 | Lineage Viewer — Add automatic re-center on graph load/page switch | Enhancement | 00 New | P2: High | Adele Pirolli | 2026-10-28 |

## Reported

| Key | Summary | Type | Status | Priority | Assignee | Updated |
| --- | --- | --- | --- | --- | --- | --- |
| BBR-7540 | Plugin; Geneious file export; Bug; Recreate GenBank export limit and allow raising or disabling it | Bug | 00 New | P1: Critical | Unassigned | 2026-12-22 |
| BBR-7300 | Plugin; Geneious; Enhancement; File export | Story | 30 In Progress | P2: High | Aaron Kurtz | 2026-12-21 |
| BBR-7301 | Plugin; XY Plot; Enhancement; Batch rename legends to business-specific terms | Story | 00 New | P2: High | Unassigned | 2026-12-21 |
| BBR-7487 | Plugin; XY Plot; Enhancement; Hide axis titles and tick labels | Story | 34 Code Review | P3: Medium | Viji Ranganathan | 2026-12-18 |
| LP-19735 | Inventory: INV-EP-06 — Registration link & sample mapping | Epic | 30 In Progress | P3: Medium | Unassigned | 2026-12-18 |
| BBR-7072 | Plugin; XY Plot; Enhancement; Stop adjacent X axis labels overlapping at tight tick spacing | Story | 00 New | P4: Low | Unassigned | 2026-12-18 |
| BBR-7071 | Plugin; XY Plot; Enhancement; Warn in-chart when invalid threshold falls back to default | Story | 00 New | P4: Low | Unassigned | 2026-12-18 |
| BBR-7070 | Plugin; XY Multi-plot; Enhancement; Key saved zoom per chart, not per table and column | Story | 00 New | P4: Low | Unassigned | 2026-12-18 |
| BBR-7262 | Plugin; General; Can plugins inherit "Theme" colors | Story | 00 New | P2: High | Unassigned | 2026-12-18 |
| BBR-7378 | Plugin; New; Sigma Experiences plugin that creates a Luma ELN Work Item from a filtered Experience table | Story | 30 In Progress | P2: High | Viji Ranganathan | 2026-12-18 |
| BBR-7423 | Plugin; Lineage Viewer; Enhancement; Use a sans-serif font | Story | 00 New | P3: Medium | Unassigned | 2026-12-18 |
| LP-20557 | Inventory: INV-EP-08: Create & receive Samples | Epic | 00 New | Unscreened | Unassigned | 2026-12-17 |
| BBR-5277 | Plugin; New; Chromatography Plot for HPLC chromatograms and peaks in Experiences | Epic | 50 In Testing | P2: High | Unassigned | 2026-12-17 |
| BBR-7488 | Plugin; XY Plot; Enhancement; Place trellis panel titles above each panel | Story | 00 New | P3: Medium | Unassigned | 2026-12-17 |
| BBR-7509 | Plugin; New; ELN Work Item from Experience table | Epic | 30 In Progress | P3: Medium | Unassigned | 2026-12-17 |
| BBR-7519 | Plugin; Contour Plot; Enhancement; Zoom in and out on 2D NMR contour plots | Story | 00 New | P4: Low | Unassigned | 2026-12-17 |
| BBR-7510 | Plugin; New; Document viewer (Base64 PDF / text) | Epic | 30 In Progress | P3: Medium | Unassigned | 2026-12-15 |
| BBR-7178 | Plugin; Gantt swimlane — experiment & workflow timeline visualisation | Epic | 30 In Progress | P3: Medium | Unassigned | 2026-12-15 |
| BBR-7484 | Plugin; New; Radar plot for multi-attribute profiles in Experiences | Epic | 00 New | P2: High | Unassigned | 2026-12-15 |
| BBR-7107 | Plugin; New; Gantt chart to view experiments | Story | 30 In Progress | P2: High | Aaron Lam | 2026-12-14 |
| LP-19734 | Inventory: INV-EP-03 — Audit & config governance | Epic | 30 In Progress | P3: Medium | Unassigned | 2026-12-09 |
| LP-19736 | Inventory: INV-EP-02 — Intent API | Epic | 30 In Progress | P3: Medium | Unassigned | 2026-12-09 |
| LP-19727 | Inventory: INV-EP-01 — Foundation | Epic | 30 In Progress | P3: Medium | Amauris Quezada | 2026-12-02 |
| BBR-7012 | Highlight upstream/downstream nodes on selection in Lineage Viewer plugin | Story | 00 New | P4: Low | Unassigned | 2026-11-23 |
| LP-19737 | Inventory: INV-EP-07 — Orchestration pre-run check | Epic | 00 New | P3: Medium | Unassigned | 2026-11-19 |
| LP-19733 | Inventory: INV-EP-05 — ELN Work Item integration | Epic | 00 New | P3: Medium | Unassigned | 2026-11-19 |
| LP-18561 | App Library extension phase 1: Dotmatics-curated, self-service app publishing from tenants to S3 | Epic | 30 In Progress | Unscreened | Unassigned | 2026-11-10 |
| BBR-7181 | Add Column — Annotate column panel (free text + Vocabulary Typeahead) | Story | 99 Closed | P2: High | Unassigned | 2026-11-05 |
| BBR-7180 | Add Column — Calculate new column panel (no Explore) | Story | 99 Closed | P2: High | Unassigned | 2026-11-05 |
| BBR-7179 | Add Column — Related data panel (no Explore) | Story | 99 Closed | P2: High | Unassigned | 2026-11-05 |
| BBR-7069 | Use scientific notation for very small chart axis values | Story | 00 New | P4: Low | Unassigned | 2026-10-13 |
