# 50 Data selection: statistics for Chapters 2–4

**Date:** 6 October 2026. **Judged against:** Ch2 v6 (`41f`, 3,347 words), Ch3 v5 (`42e`, 2,235), Ch4 v1 (`47`, 841), decisions in `45`, the repetition rules in `48` and `49a` (R7–R9), and `49c` proposal 12. **Workbook:** `data/MPLAN_research_data.xlsx` (read only; not edited). No chapter file has been edited.

**Test applied:** a figure goes in only if the argument is weaker without it. The default is "leave it out".

**Verdict in one line:** one figure in Ch2, one sentence in Ch4, no values in Ch3 (series only). Everything else goes in the findings table (Table 6.1), an appendix, or nowhere. The J-tab affordability check, as built, is not sound enough for the findings and needs rebuilding in a smaller form (section 4).

**Correction to the brief.** London Living Rent is *set* at "a third of the estimated median gross household income in the relevant London borough" (GLA LLR note 2026-27, p. 1; workbook S13). The "40 per cent of net income, net = 70 per cent of gross" rule is the GLA *planning-guidance ceiling* for intermediate housing. It is what fixes the £1,750 cap (£75,000 × 0.70 × 0.40 ÷ 12 = £1,750; note pp. 2–3). Ch2 §2.2.1 already states the one-third rule correctly. The workbook's E-tab header (row 2) describes the 40 per cent rule as the setting method, which is wrong. The GLA web page (the S12 URL) also states that ward benchmarks are "inclusive of service charges", so the J-tab caveat "service charges excluded" is wrong for London Living Rent.

---

## 1. Decision table

Row numbers are actual worksheet rows; the tabs contain blank rows, so these differ from a plain dump.

| Dataset | Decision | Chapter / section | Sentence or table it supports | Form | Word cost | S-ID; tab and row |
|---|---|---|---|---|---|---|
| **G Census 2021 tenure**: social-rented share, Thamesmead Moorings and Thamesmead East against Greenwich, Bexley and London | **Include** | Ch4 §4.1, after "in 2014, Peabody acquired most of the town's housing and undeveloped land" | Shows what is at stake locally: in both Thamesmead wards nearly half of households rent socially, mostly from a housing association. That is the stock Lesnes demolishes and replaces, and the context into which the Waterfront's tenure mix will arrive. Statement of fact only; no Waterfront inference here | One sentence | ~62 (Ch4 goes from 841 to ~903, inside the ±5% band) | S08; G rows 5, 11, 13 (Thamesmead East); 20, 26, 28 (Thamesmead Moorings); 101, 116, 131 (Bexley, Greenwich, London) |
| G Census, other wards (West Thamesmead, Abbey Wood, Belvedere, Plumstead & Glyndon), England, owner and private-rent rows | Exclude | — | Adds nothing to the one contrast the sentence needs | — | 0 | S08; G rows 35–88, 140–153 |
| **RSH Table 2.16, London row**: gross general-needs social rent £164.01; gross Affordable Rent £239.46 a week | **Include** (needs adding to the D tab through the builder; the London Affordable Rent cell £239.46 is already D row 13) | Ch2 §2.2.4, after the Scanlon (2017) quotation | Brings Scanlon's England-wide 2015/16 point up to date for London: "affordable" covers rents well above social rent. This is why Ch3 codes "tenure named" and "rent basis" separately from the share | One sentence | ~35 (Ch2 goes from 3,347 to ~3,382; no cut needed) | S11 (Table 2.16; also Table 2.2 for the gross social rent); D row 13 plus a new row |
| D London Affordable Rent gross £239.46 *against London social rent net £131–165 by bed size* (the pairing proposed in the brief) | **Reject** this pairing | — | Gross against net mixes service-charge bases. Use the Table 2.16 gross-against-gross pair above | — | — | S11; D rows 7–13 |
| D Bexley and Greenwich social rent, net, all sizes (£136.66, £145.85 a week) | Ch6 Table 6.1 only (reference row) | Ch6 §6.1 (SQ3) | Gives the rent floor that the named tenures are read against | Table row | in Table 6.1 | S11; D rows 5–6 |
| D London and England net social rent by bed size | Appendix G only, if needed to show bed-size spread | — | Not borough-level; England rows irrelevant | — | 0 | S11; D rows 7–12, 14 |
| **B ASHE 2025, lower quartile, all employee jobs, place of residence** (Bexley £20,939; Greenwich £26,953; London £25,999) | Ch6 Table 6.1 only | Ch6 §6.1 | The income measure the Living Rent was defined on: ASHE lower quartile, *all employee jobs* (Lupton and Collins, 2015, p. 21, n. 24), by residence | Table column | in Table 6.1 | S04; B rows 14–16 (column F) |
| B full-time and place-of-work rows | **Exclude** (and remove from the J tab) | — | The full-time series is not the series Living Rent uses. Workplace pay measures local jobs, not residents | — | 0 | S03/S04; B rows 5–12, 17–20 |
| A House-price-to-earnings ratios | **Exclude** | — | Ch2 §2.2.1 names the measure without a number, which is enough. The 2025 residence-based median ratios undercut a "pressure here" story (Greenwich 10.12, Bexley 9.78, London 11.35). The workplace ratios (Bexley 12.22, Greenwich 12.01, London 10.61) are inflated by low local job pay. The study is about rented tenures, not purchase | — | 0 | S01/S02; A rows 20, 36, 68, 148, 164, 196 |
| I Housing register (Bexley 1,640; Greenwich 25,377) | **Exclude** from Ch2–4. Ch6 C6 one sentence *only* once both allocation schemes are coded | Ch6 (C6 allocation), if used | Registers are not comparable: "Local authorities set their own qualification criteria" (Affordable Housing Monitor 2026, p. 28). Bexley's figure reflects its rules, not lower need. Read only beside the qualification rules, it could show that "Bexley nominations" (Lesnes, para. 8.44) draw on a narrowly defined pool | One sentence with caveat, or nothing | ~35 if used | S10; I rows 6–7 |
| H Affordable completions by tenure and s106 flag | **Exclude** from Ch2–4. Ch7 optional | Ch7, only if the discussion argues about how the Greenwich baseline is funded (C3) | Greenwich 2015-16 to 2024-25: 4,881 completions, 2,473 through s106 (50.7%), social rent plus London Affordable Rent 1,664 (34.1%). Bexley: 1,970; 712 s106 (36.1%); 481 London Affordable Rent (24.4%); no social-rent completions recorded. These are delivery, which §3.1 excludes ("does not ask whether homes will be built") | One sentence or appendix | ~40 if used | S09; H rows 5–127 |
| C Private rents (PIPR) | **Exclude** from the text and from the J tab | — | PIPR is a mean of all private rents (the stock), not new lets. Affordable Rent is capped at 80% of the *individual property's* market rent including service charges (RSH technical notes, PDF p. 23), so 80% × PIPR is not an Affordable Rent level | — | 0 | S05; C rows 15, 26, 37, 48 |
| E London Living Rent ward benchmarks 2026-27 | Ch6 Table 6.1 **only if a coded document names London Living Rent**; otherwise Appendix G | Ch6 §6.1 | Lesnes names social rent, London Affordable Rent and shared ownership. P5-TA4 names no tenure. Neither names London Living Rent so far | Table row | in Table 6.1 | S12 (method S13); E rows 6, 8 (2-bed, column D) |
| F MSOA household income | **Exclude** (and remove from the J tab) | — | A modelled *mean* gross household income for financial year ending 2023, with 95% intervals of about ±15% (e.g. £61,407 [£52,602–£71,686]). The GLA rule rests on a borough *median*; MSOAs do not match wards; the year does not match the rents | — | 0 | S06; F rows 5–11 |
| J Affordability check | **Rebuild** (section 4) | Ch6 Table 6.1; workings in Appendix G | SQ3 | Table | Table 6.1 replaces it | — |
| RSH LA trend tool 2015-25 (held in `raw/`, no S-ID): borough gross Affordable Rent (Bexley £210.05; Greenwich £227.89) and gross social rent (£152.10; £163.72), 31 March 2025 | Table 6.1 **only if a Thamesmead document names Affordable Rent (≤80%)**; otherwise exclude | Ch6 §6.1 | Gives a like-for-like gross ratio at borough level | Table row | in Table 6.1 | needs a new S-ID; sheet `Y_11`, rows "Bexley" and "Greenwich", columns `Gross_Rent` and `GN_Aff_Rnt` |
| K–O manual tabs | Not statistics | — | O_Cross_reference needs one row for each figure adopted here (rule 6 of the workbook rule) | — | — | — |
| S14 Affordable Housing Monitor; S15 allocations report; S16 programme 2026-36 | Caveat sources only; no figure adopted | — | S16's text file is empty (88 bytes), so its PDF has not been read | — | — | — |

---

## 2. Drafted text ready to paste

### Ch2 §2.2.4 (insert after the Scanlon sentence ending "only 21% social rented")

> The gap remains wide in London: in March 2025, general-needs Affordable Rent, a figure that includes London Affordable Rent, averaged £239.46 a week against £164.01 for social rent, both including service charges (Regulator of Social Housing, 2025, Table 2.16).

*Arithmetic for the reader's check, not for the text:* 239.46 ÷ 164.01 = 1.460, so Affordable Rent is 46% higher. Both figures are gross, so the service-charge basis matches. If the comparison with private rent is wanted (Table 2.16 gives £517.62), it is not recommended: that figure comes from PIPR mean stock rents (Table 2.16, note 1).

### Ch4 §4.1 (insert after "…Peabody acquired most of the town's housing and undeveloped land (Peabody, 2018 (check page))")

> At the 2021 Census, 46.5 per cent of households in Thamesmead Moorings, the ward containing the Waterfront allocation, and 43.4 per cent in Thamesmead East, on the Bexley side, rented from a social landlord, most from a housing association rather than the council; the figures for Greenwich, Bexley and London were 31.0, 14.7 and 23.1 per cent (Office for National Statistics, 2023).

*Checks:* 2,145 ÷ 4,616 = 46.5%; 2,477 ÷ 5,707 = 43.4%. Housing association ("other social rented") as a share of social renting: 1,821 ÷ 2,145 = 85% and 2,011 ÷ 2,477 = 81%. The Waterfront ward is confirmed by the Reg 19 allocation header ("Address: Thamesmead Waterfront, SE28 Ward: Thamesmead Moorings"; `data/documents/greenwich/RBG_Reg19_Local_Plan_Part4_site_allocations_EXTRACT.txt`, line 3867). The Lesnes planning statement does not name its ward, so the sentence deliberately does not place Lesnes in Thamesmead East. Check against the Bexley ward map before adding "which contains the Lesnes Estate".

### Reference-list entries

Chapters use full corporate names in citations ("Office for National Statistics, 2026"), so the entries follow that style rather than ONS/RSH/GLA abbreviations.

- Office for National Statistics (2023) *Census 2021: TS054 Tenure, 2022 wards and local authorities*. Nomis. Available at: https://www.nomisweb.co.uk/datasets/c2021ts054 (Accessed: 6 October 2026). [S08]
- Regulator of Social Housing (2025) *Private registered provider social housing stock and rents in England 2024-25: additional tables*. Available at: https://www.gov.uk/government/statistics/private-registered-provider-social-housing-stock-and-rents-in-england-2024-to-2025 (Accessed: 6 October 2026). [S11; replaces the Ch3 placeholder "Regulator of Social Housing (n.d.)"]

For Table 6.1 and Appendix G only (not Ch2–4):

- Office for National Statistics (2025) *Annual Survey of Hours and Earnings 2025 provisional: place of residence by local authority, Table 8.7a*. Available at: https://www.ons.gov.uk/employmentandlabourmarket/peopleinwork/earningsandworkinghours/datasets/placeofresidencebylocalauthorityashetable8 (Accessed: 6 October 2026). [S04; replaces the Ch3 placeholder "Office for National Statistics (n.d.)"]
- Greater London Authority (2026a) *London Living Rent: updated rent benchmarks for 2026-27*. Available at: https://www.london.gov.uk/media/111839/download (Accessed: 6 October 2026). [S13; the existing "Greater London Authority (2026)" entry in Ch2 and Ch3 becomes 2026a]
- Greater London Authority (2026b) *London Living Rent ward benchmark data 2026-27*. Available at: https://www.london.gov.uk/programmes-strategies/housing-and-land/buying-and-owning-home/london-living-rent (Accessed: 6 October 2026). [S12]
- Savills (2015) *Living rent methodology*. London: Savills for the Joseph Rowntree Foundation and National Housing Federation. [Held at `data/literature/affordability_measurement_2026/Savills_2015_Living_Rent_methodology.pdf`; not yet in the Sources tab; URL to add]
- London Assembly Research Unit (2026) *Affordable Housing Monitor 2026*. Available at: https://www.london.gov.uk/sites/default/files/2026-07/Affordable%20Housing%20Monitor%202026.pdf (Accessed: 6 October 2026). [S14; caveats only]

---

## 3. Ch3 §3.7 benchmark table, filled

**Placement rule.** Ch3 fixes the series, reference date, unit and pairing; it carries **no values except the thresholds**. The values appear once, in Table 6.1 (Ch6), with workings in Appendix G (`49a` R7–R9). Putting values in Ch3 would force Table 6.1 to repeat them.

### 3a. Replacement table for Ch3 §3.7

| Tenure (if named) | Rent figure (reference date; source) | Compared with | Threshold |
|---|---|---|---|
| Social rent | Borough average general-needs **net** rent, large private registered providers, all sizes, 31 March 2025 (Regulator of Social Housing, 2025, Table 2.6) | Lower-quartile gross annual pay, all employee jobs, by place of residence, April 2025 (Office for National Statistics, 2025, Table 8.7a) | 28% of net earnings (Lupton and Collins, 2015, p. 21). Reported as a reference row, not pass or fail |
| London Affordable Rent | GLA benchmark weekly rent by bedroom, 2026-27, **excluding** service charges (Greater London Authority, to obtain) | As for social rent | 28% of net earnings × 1.0 (1-bed), 1.3 (2-bed), 1.6 (3-bed) (Savills, 2015, p. 6); one-sided test |
| London Living Rent | GLA ward benchmark, 2-bed, 2026-27, **including** service charges, for the ward of each site (Greater London Authority, 2026b) | London median gross household income, 2021-22 to 2023-24; £75,000 eligibility cap (Greater London Authority, 2026a, p. 1) | One third of gross household income (the GLA's setting rule); 40% of net income, net = 70% of gross (GLA ceiling; 2026a, pp. 2–3) |
| Affordable Rent (≤80%) | Borough average general-needs **gross** Affordable Rent, all providers, 31 March 2025 (Regulator of Social Housing, 2025, local authority trend tool) | Gross social rent, same borough and date | Ratio only; no income threshold |
| Shared ownership | As stated in the document | Household income cap as stated | Stated, not converted |

Add after the table:

> Figures are the latest available at the cut-off and are not uprated: social rent and earnings share a March–April 2025 reference date; GLA benchmarks apply to 2026-27. Because net earnings are not modelled, the Living Rent comparison is one-sided: a rent above 28 per cent of gross earnings must exceed 28 per cent of net, while a rent below it is reported as not shown to exceed the threshold. Sample schemes report their rent basis as written and are not benchmarked.

**Why each change.**
- *Earnings series:* the Living Rent uses ASHE lower quartile for **all employee jobs** (Lupton and Collins, 2015, p. 21, n. 24: "Table 8.1a Weekly pay – Gross (£) – For all employee jobs"). The current J tab uses full-time.
- *Net conversion:* the 70% net-to-gross factor is a GLA assumption for household income at intermediate levels. Living Rent derives its 28% from Savills' own tax-and-benefit modelling and states that "the 33% of gross earnings translates into 28% net" (Savills, 2015, p. 6). Applying 0.70 to Living Rent rows mixes two bodies' assumptions. The one-sided test avoids any conversion.
- *Affordable Rent row:* the current row pairs Affordable Rent with "net household income at intermediate eligibility bands | 40%". Affordable Rent is a *low-cost rental* tenure, let to households eligible for low-cost rent at up to 80% of market rent including service charges (RSH technical notes, PDF p. 23). Cosh (2020), quoted in Ch2 §2.2.1, is about *intermediate* rent at 80%, a different product. The 40%-of-net rule belongs to intermediate housing only. The gross figure also includes service charges, while Living Rent excludes them (Savills, 2015, p. 6). So the honest comparison is a gross-to-gross ratio with social rent.
- *London Living Rent row:* the "one third" wording is correct; the ceiling and the £75,000 cap are added so the reader sees both GLA rules. The MSOA incomes are dropped.

**Word cost (Ch3):** about +100 (table +40; paragraph +60). Ch3 has about 65 words of headroom. Pay with the two cuts already identified in `49c` §9: merge §3.10 steps 2–4 into one sentence (−25) and shorten the §3.2 performance-principle clause (−20). Net about +55, which keeps Ch3 near 2,290.

### 3b. Values for Table 6.1 (Ch6) and Appendix G, computed from the workbook

| Row | Rent as published | Annual or derived | Paired income | Result |
|---|---|---|---|---|
| Social rent, Bexley | £136.66/wk net (S11; D row 5) | × 52 = £7,106.32 | £20,939 (S04; B row 15) | 7,106.32 ÷ 20,939 = **33.9%** of gross lower-quartile pay |
| Social rent, Greenwich | £145.85/wk net (S11; D row 6) | × 52 = £7,584.20 | £26,953 (S04; B row 16) | 7,584.20 ÷ 26,953 = **28.1%** |
| London Living Rent 2-bed, Thamesmead Moorings | £1,181/month incl. service charges (S12; E row 8) | One-third rule: × 12 × 3 = £42,516. Ceiling: × 12 ÷ 0.28 = £50,614 | London median gross household income £52,067; cap £75,000 (S13 p. 1) | Rent = 14,172 ÷ 52,067 = **27.2%** of the London median |
| London Living Rent 2-bed, Thamesmead East | £1,354/month (S12; E row 6) | £48,744; £58,029 | as above | 16,248 ÷ 52,067 = **31.2%** |
| London Affordable Rent | **to obtain** (section 5) | 1-bed limit = 0.28 × LQ pay ÷ 52 (gross-earnings bound) | B rows 15–16 | Fails only if the weekly rent exceeds 0.28 × e × (LQ ÷ 52) |
| Affordable Rent (only if named) | Bexley £210.05; Greenwich £227.89/wk gross (trend tool) | — | Gross social rent £152.10; £163.72 | Ratios 1.381; 1.392 |

The two social-rent rows are not pass or fail. An all-sizes average cannot be matched to a bedroom-specific Living Rent: with the 2-bed factor of 1.3, the gross-earnings bound becomes 7,106.32 ÷ (0.28 × 1.3) = £19,523 for Bexley, below £20,939, so the result is not shown either way.

---

## 4. The J tab: is it sound enough for the findings?

**No, not as built.** Recomputed (formulas are not cached): gross income needed = monthly rent × 12 ÷ (threshold × 0.70).

| J row | Rent (£/month) | Income needed | Compared with | Ratio | Main problem |
|---|---|---|---|---|---|
| 9 Social rent, Bexley | 136.66 × 52 ÷ 12 = 592.19 | 7,106.32 ÷ 0.196 = **£36,257** | £31,200 (full-time LQ) | 1.162 | Wrong earnings series (full-time, not all employee jobs); GLA 70% applied to a Living Rent threshold; all-sizes rent against a single-adult threshold |
| 10 Social rent, Greenwich | 632.02 | 7,584.20 ÷ 0.196 = **£38,695** | £33,475 | 1.156 | Same |
| 11 London Living Rent, Thamesmead East | 1,354 | 16,248 ÷ 0.28 = **£58,029** | £61,407 (MSOA mean) | 0.945 | Ceiling rule presented as the setting rule; modelled mean (±15%), not the median; FYE2023 income against 2026-27 rent; ward ≠ MSOA; wrong caveat (benchmarks *include* service charges) |
| 12 London Living Rent, Thamesmead Moorings | 1,181 | 14,172 ÷ 0.28 = **£50,614** | £62,956 | 0.804 | Same |
| 13 Private 2-bed, Greenwich | 1,932 | 23,184 ÷ 0.28 = **£82,800** | £62,956 | 1.315 | Market rent is not a named tenure; PIPR is a stock mean; 40% intermediate ceiling applied to market housing |
| 14 Affordable Rent 80%, Greenwich | 1,932 × 0.8 = 1,545.60 | 18,547.20 ÷ 0.28 = **£66,240** | £62,956 | 1.052 | 80% of a stock mean is not an Affordable Rent level; a low-cost tenure tested against an intermediate threshold |

**Mismatches flagged (all those asked about):**
1. *Mean vs median household income:* MSOA figures are model-based means; the GLA rule rests on a borough median (S13 p. 1). Drop.
2. *Individual vs household:* Living Rent rows rightly use individual earnings, but on the wrong series. GLA rows use household income, but the wrong statistic.
3. *All-sizes social rent vs bed-size thresholds:* not reconcilable with the workbook data. Keep social rent as a reference row only.
4. *Service charges:* RSH net excludes them; RSH Affordable Rent and Table 2.16 figures are gross; London Living Rent benchmarks include them; London Affordable Rent benchmarks exclude them. Each row must say which. RSH average service charges cover only stock that has a charge (Table 2.2, note 1).
5. *Provider coverage:* RSH social rent is from large providers only (≥1,000 units) and excludes council stock (Tables 2.5/2.6 headers; technical notes, PDF p. 25). In Greenwich, 18.6% of households rent from the council (G row 117), so the borough figure describes housing-association rents. That is the right figure for Peabody's Thamesmead, but it must be stated.
6. *MSOA confidence intervals:* about ±15% (F rows 5–11). Too wide for a threshold comparison.

**Minimal defensible version:** the five rows in 3a and 3b. Low-cost rents (social rent, London Affordable Rent) go against ASHE lower-quartile all-employee residence pay using the one-sided Living Rent test, by bedroom where the rent is bedroom-specific. London Living Rent goes against the GLA's own two rules and the London median and cap from the same GLA note. Affordable Rent, if named, appears as a gross-to-gross ratio with social rent. Shared ownership is stated and not converted. Drop rows 13–14 and the F tab from the check. Fix the E-tab header and the J caveats in the builder.

---

## 5. Caveats to carry into the text or the table notes

- **Census 2021:** household tenure, not dwellings; 2022 ward boundaries; "other social rented" covers all housing associations and similar landlords, not Peabody alone; taken during the pandemic.
- **RSH 2025:** rents as at 31 March 2025; large providers only for social rent and all providers for Affordable Rent (Table 2.16 header); Affordable Rent averages include London Affordable Rent units (technical notes, PDF p. 25), which pulls the average towards social rent. The Ch2 gap is therefore, if anything, understated.
- **ASHE 2025:** provisional; individual employees, not households; "all employee jobs" includes part-time work; sampling error is not shown in the workbook.
- **London Living Rent:** borough income is the London figure rescaled by ASHE median residence earnings for 2023–25, varied by ward flat prices (±20%) and capped at £1,750 (S13 pp. 1–3).
- **Completions (H):** for some GLA-funded schemes from 2020-21, social rent and London Affordable Rent cannot be separated and are counted as social rent (Affordable Housing Monitor 2026, p. 9). Completions are delivery, not commitment.
- **Register (I):** not comparable between boroughs (Affordable Housing Monitor 2026, p. 28). The workbook's London total (341,009, "sum of boroughs reporting") differs from the Monitor's 341,421; check before any use.
- **Units:** no share in this note is converted between homes, habitable rooms and floorspace.

---

## 6. Missing data: what is necessary

Only two items are necessary. Both come from official sources and need no paid tools.

1. **GLA London Affordable Rent benchmark rents for 2026-27, by bedroom.** Lesnes's offer names London Affordable Rent (Peabody, 2021, para. 8.40B). Without these figures, that Table 6.1 row is empty. Source: the GLA's own publication of LAR benchmarks (Affordable Homes Programme Capital Funding Guide, rent benchmarks section, on london.gov.uk). Save the GLA file to `raw/` and add an S-ID. A housing-association policy found online gives derived 2026-27 figures, but it is not an official source and should not be used.
2. **Bexley and Greenwich housing allocation schemes (Housing Act 1996, Part 6).** These are documents rather than statistics, but they are necessary for C6, and without them no register figure can be read. They are already listed in Ch3 §3.4; the K tab has no rows for them yet. Source: each council's website.

**Already held, needing only an S-ID or a builder row:** RSH Tables 2.16 and 2.2 London rows (extend S11 and the D tab); Savills (2015) *Living rent methodology* (new S-ID); the RSH local-authority trend tool (new S-ID, only if an Affordable Rent row is needed).

**Not needed:** temporary-accommodation numbers, CORE lettings data, further MSOA data, and HMRC tax rates. Tax rates would only make the Living Rent test two-sided; that is optional, not necessary.
