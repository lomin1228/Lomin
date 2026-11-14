# 53 HARVEST: missing documents (6 October 2026)

All files were downloaded on 6 October 2026 from open official sources: GLA, the two councils, and the Bexley Public Access portal, which needs no login. No credentials were used. Each PDF was checked with `file`. Quotations are verbatim from the saved files. Where a quotation comes from OCR (scanned s106 and committee report), it is marked **[OCR]** and must be checked against the PDF page image before submission. No chapter file was edited.

Page convention: "PDF p." is the page in the saved file. "p." alone is the printed page number.

---

## Item 1. London Affordable Rent (LAR) benchmarks: found, but there is **no 2026-27 GLA table**

**Result.** The GLA set and published LAR weekly benchmarks only for **2017-18 to 2022-23**. For later years the GLA tells providers to uprate the figures themselves under the Rent Standard. No GLA or gov.uk document publishes 2023-24, 2024-25, 2025-26 or 2026-27 LAR figures. The latest official year is **2022-23**. The benchmarks **exclude service charges**.

**Files** (statistics in `data/statistics/raw/`; text copies in `data/documents/rents/`):

- `raw/gla_AHP_2016-21_Funding_Guidance_Nov2016.pdf`: GLA (2016), *Homes for Londoners: Affordable Homes Programme 2016-21 Funding Guidance*, November 2016 (workbook **S19**)
- `raw/gla_AHP_2016-23_page_LAR_benchmarks_2017-23.txt`: GLA web page, *Homes for Londoners: Affordable Homes Programme 2016-2023*, benchmark table (workbook **S20**)
- `raw/gla_CFG_Section3_Housing_for_rent_Mar2026.pdf`: GLA *Affordable Housing Capital Funding Guide*, Section 3, "Last update: 4 March 2026" (workbook **S21**)
- `raw/gla_Affordable_Housing_Monitor_2023.pdf`: secondary only (monthly conversions)

**Uprating rule**: AHP 2016-21 Funding Guidance, p. 7 (PDF p. 7), para 8:

> "The starting point for London Affordable Rent should be the benchmarks for homes which are let in 2017/18, set out in the table below. These benchmarks reflect the formula rent cap figures for social rents uprated by CPI for September 2016 plus one per cent. These benchmarks will be uprated each April by the increase in CPI (for the previous September) plus one per cent and updated benchmarks will be published by the GLA on an annual basis."

Table 1 heading (p. 7): "2017-18 Benchmark (weekly rents, exclusive of service charge)".

**Service charges**: same document, p. 8, para 10:

> "Providers have the flexibility to charge less than the benchmark. The benchmark rents do not include service charges, which may be charged in addition."

Note: the base year in this guidance is **2017-18**, uprated from the 2016 formula rent caps. The guidance does not set "2016-17 benchmarks" (the brief's wording).

**End of GLA publication**: GLA web page (S20), text seen:

> "As set out in the 2016-21 Affordable Homes Programme Funding Guidance, the GLA updated its London Affordable Rent weekly rent benchmarks on an annual basis, updating each one by the increase in CPI for the previous September plus 1%. The weekly rent benchmarks from 2017/18 to 2022/23 are shown in the table below. For subsequent years, providers should apply their own updates to the benchmarks in line with the social housing rent-setting guidance published by the Regulator."

Capital Funding Guide s. 3 (March 2026), PDF p. 5, para 3.2.6:

> "Investment Partners should let London Affordable Rent homes at the applicable London Affordable Rent benchmark as calculable using the method defined in the Affordable Homes Programme 2016-23 funding contract and in line with national legislation and regulatory guidance. The weekly rent benchmarks from 2017/18 to 2022/23 are published on the GLA website and are not inclusive of service charges, which may be charged in addition. For subsequent years, providers should apply their own updates to the benchmarks in accordance with the Policy Statement on Rents for Social Housing and the Rent Standard and Guidance."

**Figures** (£ per week, London-wide, excluding service charges; GLA web page S20; 2017-18 also in S19 Table 1):

| Bedrooms | 2017-18 | 2018-19 | 2019-20 | 2020-21 | 2021-22 | 2022-23 |
|---|---|---|---|---|---|---|
| Bedsit and 1-bedroom | 144.26 | 150.03 | 155.13 | 159.32 | 161.71 | 168.34 |
| 2 bedrooms | 152.73 | 158.84 | 164.24 | 168.67 | 171.20 | 178.23 |
| 3 bedrooms | 161.22 | 167.67 | 173.37 | 178.05 | 180.72 | 188.13 |
| 4 bedrooms | 169.70 | 176.49 | 182.49 | 187.42 | 190.23 | 198.03 |
| 5 bedrooms | 178.18 | 185.31 | 191.61 | 196.78 | 199.73 | 207.93 |
| 6 or more bedrooms | 186.66 | 194.13 | 200.73 | 206.15 | 209.24 | 217.82 |

**Workbook**: S19–S21 were added to `SOURCES` in `build_research_workbook.py`, with a new auto tab `D2_LAR_benchmarks` that parses the S20 table. The builder was rerun with `/tmp/ocrenv/bin/python` and a Changelog row was added. No `O_Cross_reference` rows were added because no chapter cites these figures yet.

**Link to Lesnes.** The Lesnes s106 ties LAR rents to these benchmarks, with a fallback for years without a published table. Schedule 1, deed p. 17 (PDF p. 5), definition of "London Affordable Rented Housing" **[OCR]**:

> "(b) excluding Service Charges, no higher than (i) the relevant benchmark rents published by the GLA annually or (i) [sic, OCR; probably (ii)] if no such benchmark rents have been published by the GLA in the last 12 months, the latest relevant benchmark rents published by the GLA plus any increase permitted under the Rent Standard;"

**Gap.** A 2026-27 LAR figure would have to be calculated. One route is the 2022-23 benchmark uprated by the Rent Standard limits for 2023-24 to 2026-27 (the 2023-24 limit was a 7% ceiling, not CPI+1%). That figure would be **derived, not official**. The Rent Standard and Policy Statement on Rents documents were not downloaded in this harvest. Housing-association derived tables were not used.

---

## Item 2. Allocation schemes: both found

### LB Bexley: *Housing Allocations Policy 2021* (adopted at Public Cabinet 26 July 2021; still the current link)

File: `data/documents/allocations/LBB_Housing_Allocations_Policy_2021.pdf` (+ `_pages.txt`).

- **Context** (Bexley web page, saved as `LBB_housing_policies_webpage_2026-10-06.txt`): "The Council has no housing stock of its own and relies on nominations from housing providers to enable offers of accommodation to be advertised through the Council's Choice Based Lettings Scheme."
- **Residency test** (p. 4, "A) Length of residency in the Borough"): "All Applicants must be currently resident in the London Borough of Bexley and have lived in the borough continuously for the last five years." It lists exemptions (a)–(g): armed forces, accepted homeless households owed the full duty, Bexley care leavers and others. Then: "The Head of Housing may waive the five-year residency rule in other exceptional cases."
- **Decant / regeneration priority.** There is **no separate decant or estate-regeneration category** (searches for "decant" and "regenerat" return nothing). The only related wording sits under Band 1 "Unsanitary or overcrowded housing or otherwise living in unsatisfactory housing conditions" (p. 10): "Demolition or Compulsory Purchase Order (CPO). Where the applicant's property is subject to demolition or subject to a CPO for redevelopment and where the said household is particularly vulnerable, e.g., being surrounded by voids and therefore isolated." Band 1 for demolition is therefore **conditional on vulnerability**, not automatic.
- **Nominations to housing associations** (p. 14): "The homes to which the Council have nomination rights are let through the Choice Based Letting System (CBL)." Also: "The final decision to award a tenancy will be made by the social housing provider." And: "The Council will also give priority to certain categories of need where it is considered that this is necessary in order to achieve broader Council priorities. This can be through a Local Lettings Plan for new build properties, and on a case by case basis."
- **Local Lettings Plans** (p. 16): "Local Lettings Plans ("LLPs") are sometimes put in place for a specific area or estate in response to particular local circumstances. They are designed by the housing associations following detailed consultation with the Council and an equality act assessment." Housing-association refusal grounds are on the same page.
- **Sub-regional / pan-London.** No pan-London, sub-regional or Housing Moves scheme is named. The only cross-boundary mechanism is "Reciprocal arrangements" (p. 17): "In very specific circumstances the Council may request or agree a reciprocal arrangement with another local authority or a housing association." Accepted reciprocals are "placed in Band One as an exceptional case and be made one reasonable offer."

### Royal Borough of Greenwich: *Allocations Scheme (Effective January 2025)*

File: `data/documents/allocations/RBG_Allocations_Scheme_Jan2025.docx` (+ `.txt`). **The council publishes this only as a DOCX. There is no PDF.** Cite by section. Section 1 says: "The scheme has been reviewed and amended after borough wide consultation and Cabinet approval in March 2024."

- **Residency test** (s. 2.2.2 "Local Connection Requirement"): "The main housing applicant must have five years continuous residency in the borough at the point of application before they can join the housing register." The exempt groups listed first are "Pan London nomination agreements" and "Existing council and housing association tenants who live in the borough".
- **Decant priority** (s. 4.4.1 banding table, Band A): "RBG Decants – RBG tenants whose homes are being demolished." Section 6.4.1 "Decant Schemes": "When the Council is redeveloping a site, or carrying out substantial repair and improvement programmes, arrangements are made to ensure the rehousing of tenants. These programmes are delivered according to specific policies designed to meet the need of the scheme and the residents. Tenants who are required to move to enable the Council to demolish or carry out major works to their homes are placed within priority Band A with their tenancy commencement date as the date of priority." **Analytical note:** this priority applies to *RBG* (council) tenants. Thamesmead Waterfront land is held by Peabody, so the decant band does not obviously cover Peabody tenants. This is an inference and has not been checked against any Thamesmead lettings plan.
- **Separate regeneration policies** (s. 9.7): "There are separate allocations policies for applicants with priority from regeneration areas." These separate policies were **not found** on the council site in this harvest.
- **Direct offers for decants** (s. 9.3) include "In order to facilitate a decant programme".
- **Nominations to housing associations** (s. 9.4): "The Council works in partnership with Housing Associations to provide social housing so applicants on the housing register will also be considered for nomination to Housing Association properties. Applicants are considered for nomination using the same criteria as for lettings to Council properties. However, where there is an agreed Local Lettings Plan (8.1.1), nominations will be made in line with this." The cross-reference reads "8.1.1" in the source, but the Local Lettings Plan clause is 9.1.1.
- **Local Lettings Plans** (s. 9.1.1): "The Council may agree a Local Lettings Plan for a particular Council block/estate and with individual housing associations for specific developments to reflect local circumstances and to facilitate viable and sustainable communities."
- **Pan-London** (s. 12.3 "Moves across London"): "The Housing Moves scheme is run by the Greater London Authority and is aimed at social housing tenants who want to move from one part of London to another." Reciprocals (s. 12.2) are "usually on a like for like basis and applicants are awarded Band B1."

### GLA programme rule on pan-London nominations (from Item 1 source S19)

AHP 2016-21 Funding Guidance, p. 8, para 12: "In order to increase pan-London mobility in the affordable sector, and ensure new homes can meet a London-wide need, providers will be required to offer the nomination rights to 5 per cent of the new homes delivered on each site through the GLA's Housing Moves scheme. On sites of 150 homes or more this will be increased to 10 per cent of lettings."

---

## Item 3. Greenwich Reg 19 Policy H2 and P5-TA4: found; **P5-TA4 does not cross-refer to H2**

Files: `data/documents/greenwich/RBG_Reg19_Local_Plan_Part5_housing.pdf` (Appendix A Part 5, printed pp. 301–375) and `RBG_Reg19_Local_Plan_Part4_site_allocations.pdf` (Part 4, printed pp. 226–300), both with page-marked `.txt` copies. Both were downloaded directly from the council committee server.

**Policy H2 Affordable Housing**, p. 323 (Part 5 PDF p. 23), full policy text as seen:

> "Policy H2: Affordable Housing
> 1. There is an overall target for 50% of all new homes in Royal Greenwich to be affordable. This will be achieved through:
> a. securing affordable homes from a range of Council-led initiatives;
> b. requiring a minimum of 50% affordable housing on public sector land unless there is a portfolio agreement with the Mayor of London;
> c. requiring a minimum of 50% for Locally Significant Industrial Sites (LSIS) and Non-Designated Employment Sites appropriate for residential uses where the scheme would result in a net loss of industrial capacity; and
> d. a minimum of 35% affordable housing on gross residential development on all other major developments.
> 2. The following tenure split of affordable products should be applied to residential development:
> a. 60% low-cost rented products as Social Rent; and
> b. 40% intermediate products which meet the definition of genuinely affordable housing, with a preference for intermediate rented products over shared ownership.
> 3. Affordable housing should be provided on-site. Off-site provision or a payment in lieu will only be accepted in exceptional circumstances.
> Viability
> 4. As per London Plan 2021 Policy H5 developments can either follow the "viability tested route" or the "fast track route".
> 5. Viability appraisals and reviews are required for developments following the viability tested route in accordance with the London Plan 2021. These must be published for public scrutiny.
> 6. Developments can follow the fast track route if:
> a. they provide 35% affordable housing, with a policy compliant tenure mix. Where developments follow the fast track route they will not be subject to a viability appraisal. A viability appraisal will be necessary if amendments are proposed to lower the affordable housing provision to less than 35% following the grant of planning permission; or
> b. a minimum of 50% affordable housing on public sector land, Locally Significant Industrial Sites and Non-Designated Employment Sites appropriate for residential uses where the scheme would result in a net loss of industrial capacity. A viability review will be necessary if amendments are proposed to lower the affordable housing provision to less than 50% following the grant of planning permission.
> 7. Applicants must seek grant funding at the earliest opportunity to increase the amount of affordable housing delivered."

Reasoned justification, p. 324: para 4.30 says the target responds to an LHNA need "for 54% of dwellings to be affordable". Para 4.34: "Affordable housing percentages will be measured by habitable rooms. For developments of 10 or more homes, a minimum of 35% by habitable room should be affordable." Para 4.33: "Intermediate rents should be based on affordability as a percentage of income rather than affordability as a percentage of market rent, as London Living Rent or Key Worker Living Rent are."

**Policy P5-TA4 Thamesmead Waterfront**, pp. 251–253 (Part 4 PDF pp. 26–28):

- There is **no reference to Policy H2** and **no use of the words "affordable" or "social rent"** anywhere in paras 1–30 (whole policy text searched).
- The only tenure wording is para 12 (p. 252): "Every neighbourhood must provide a mix of housing types and tenures. Family sized units should be provided throughout the site, with consideration given to providing a higher proportion of family sized units where these would benefit from proximity to parks/natural spaces or social infrastructure."
- Para 2 (p. 251): "The New Town will deliver approximately 15,000 homes …". Para 4: "… the potential to deliver up to 15,000 homes, with the bulk of these being delivered beyond the Plan period."
- Para 3 (p. 251): "Development proposals within the New Town boundary shown on the Policies Map must be in accordance with a Strategic Framework Masterplan and Design Code prepared collaboratively with, and endorsed by the Council. Neighbourhoods, as they are brought forward, should be accompanied by detailed masterplans and/or design codes that reflect and build upon the principles and parameters set out in this policy and the government's New Towns policy and placemaking principles."
- Para 30 (p. 253): "Delivery and implementation of the New Town will be led by an appropriate delivery body agreed by the Government, the Peabody/ Lendlease Joint Venture, the Royal Borough of Greenwich and the Greater London Authority through the New Towns process."

For contrast, P5-TA5 Gallions Reach Health Centre (earlier extract, line ~4110) states: "The scheme should provide 50% affordable homes."

**Interpretive note.** H2 would still apply to the Waterfront as a borough-wide development-plan policy once adopted. The point is that the allocation adds no site-specific affordable figure, unlike TA5, and defers to a masterplan and to "the government's New Towns policy".

---

## Item 4. Lesnes Estate 21/01948/OUTEA: decision notice and s106 found; GLA Stage 2 report **not found**

Bexley Public Access needs no login and documents download freely. Files are in `data/documents/lesnes/` (see the README there for every URL).

**Dates** (portal Dates/Summary tabs, seen 6 Oct 2026):

- Application received and validated: 11 June 2021
- **Planning committee ("Actual Committee Date"): Thursday 13 October 2022.** This is corroborated by the GLA EIR response ("its decision on 13 October 2022 to resolve to approve") and by the Berry letter.
- **s106 agreement dated 16 December 2025** (executed deed front page, Dentons) **[OCR]**: "Agreement Under Section 106 of the Town and Country Planning Act 1990 (as amended) relating to Land bound by Harrow Manorway, Yarnton Way, Lensbury Way and Maran Way London Dated 16 December 2025 The London Borough of Bexley (the Council) Peabody Trust (the Owner)"
- **Decision notice: date of decision 23 December 2025** (decision notice PDF p. 1, text layer): "TAKE NOTICE that Bexley Council, the Local Planning Authority under the Town and Country Planning Acts, HAS GRANTED OUTLINE PLANNING PERMISSION … Date of Decision : 23rd December 2025". Portal permission expiry date: 23 December 2028.
- **GLA Stage 2.** Not found. The GLA reference is "GLA 2021/0853/S2" (Berry letter, published 18 Oct 2023, already held). The GLA EIR response MGLA250723-2675 of 16 August 2023 states: "A Stage 2 referral has not occurred and a Stage 2 decision has not been made by the Mayor of London." The attached emails show the GLA waiting for the s106 (17 Oct 2022): "Yes, we'll need the final draft of the s106 to progress this scheme to Stage 2." No Stage 2 report or Mayor's decision letter is on the Bexley portal document list, and none was found on london.gov.uk. Because the decision issued on 23 Dec 2025, the Stage 2 stage was presumably completed between mid-2025 (the draft s106 was posted 19 June 2025) and 16 December 2025. **This is an inference, not a documented date.** Stage 1 report: GLA/0692/S1/01, 10 August 2021 (EIR page); not obtained.

**Ward: Thamesmead East.** Portal Details tab: "Ward | THAMESMEAD EAST". ONS-derived record (`ward_E05011232_findthatpostcode.json`): code E05011232, parent E09000004 (Bexley), in force from 3 May 2018 (The London Borough of Bexley (Electoral Changes) Order 2017). Bexley also has a ward called "Lesnes Abbey", which is **not** the estate's ward; do not confuse the two. A Bexley ward map PDF was not saved: the council ward-boundaries URL returned 404, and the councillor finder lists ward names only.

**Key binding passages** (s106 Schedule 1, deed page numbers as printed; all **[OCR]**):

- Affordable Housing Minimum (p. 14): "the minimum quantum of 35% (thirty-five per cent) by Habitable Room of the total number of Residential Units to be provided as Affordable Housing".
- Affordable Housing Cap (p. 13): "Z = Y + ((X- Y) *50%) where (a) "Y" is 1,397, being the number of Habitable Rooms in the 368 Re-Provided Affordable Residential Units".
- Target tenure split (p. 15): "the provision of 60% (by Affordable Housing Unit) for lower cost Affordable Housing such as London Affordable Rented/Social Rented Housing); and 40% for intermediate housing units (by Affordable Housing Unit) such as London Shared Ownership Units".
- Para 1.1 (p. 20): "The Owner covenants the Affordable Housing Units shall together not exceed 50 per cent (by Habitable Room) of the total number of Residential Units (unless otherwise agreed with the Council) in addition to the reprovision of the existing affordable housing floorspace (the Target Floorspace as set out in paragraph 4 in this Schedule) and shall be no less than the Affordable Housing Minimum …"
- Para 2.1(b) (p. 21): "not to Demolish any Existing Affordable Housing Unit in a Phase until alternative accommodation has been offered and provided to all Existing Tenants of that Phase; in accordance with the Peabody's Landlord Offer and the GLA Service Charge Charter".
- Para 4.1–4.3 (p. 23): "4.1 The Owner shall provide no less than 29,890 net internal square metres floorspace of London Affordable Rented Housing or Social Rented Housing … (the Target Floorspace). 4.2 As part of the Target Floorspace, the Owner shall provide up to 61 Replacement Social Housing Units in accordance with Peabody's Landlord Offer, for the Existing Tenants on the Site unless it can demonstrate to the Council that such Existing Tenant has confirmed it does not require a Replacement Social Housing Unit. 4.3 Where any Replacement Social Housing Unit is not required for the re-housing of the Existing Tenants pursuant to paragraph 4.2, those Affordable Housing Units shall be provided as London Affordable Rented Housing Units or Social Rent for nomination by the Council …". Note: the deed says "net internal square metres", but the committee report gives the same 29,890 figure as "sq.m (GIA)". This is a unit discrepancy to flag; do not convert.
- "Nominations Agreement" (p. 19): "… PROVIDED ALWAYS that the nominations cascade shall not apply to the Replacement Social Housing Units and the following arrangements will apply in order of priority: • Existing Tenants will have first priority for nominations; • 100 percent of remaining first lets to be provided to nominees of the Council and 80 per cent of all subsequent lets to be provided to nominees of the Council."
- Shared ownership local priority (para 3.3, p. 23): "to dispose of the London Shared Ownership Housing Units to households resident in LBB …".
- Eligible Renter (p. 16): household income cap "£60,000"; Eligible Purchaser cap "£90,000".
- "Mayor's Funding Guidance" (p. 18) is defined as the AHP 2016-21 Funding Guidance (November 2016), the same document as workbook S19.

**Peabody Landlord Offer** (s106 Appendix E, pp. 12–13) **[OCR]**: "If you are an existing Peabody resident on either an assured or secure tenancy you'll be offered a new home in South Thamesmead. Your tenancy rights won't change." And (p. 13): "Your rent will be set and regulated in the same way it is now. … If you move to one of the new homes we are building in South Thamesmead your rent is likely to be higher than it is currently. … we will be increasing your rent gradually over a period of ten years." Compensation (p. 12): "You will receive a payment of £6,400."

**Committee report** (Case sheet PT1, PDF p. 18) **[OCR]**: "The Illustrative Masterplan, which proposes 1,849 dwellings demonstrates that there could be a total of 647 affordable homes, of which 61 are social rented (for existing Lesnes Estate tenants who wish to say [sic] in South Thamesmead), 307 are London affordable rent and 279 are shared ownership." PDF p. 46: "It is noted the Illustrative Masterplan would resultin [sic, OCR] an overall reduction in the number of social rented units of 43 compared with the existing situation …". Same page: "The balance of any social or London Affordable Rented homes not needed for rehousing will be available for Bexley nominations." Recommendation summary, PDF p. 2: "The proposed tenure mix of 54% social / affordable rent and 46% intermediate is not in line with current policy requirements (70% / 30% split) …". This 54/46 differs from the 57/43 on PDF p. 18 and from the s106 60/40 target; record all three as published. Decision condition 6 (decision notice PDF p. 4) sets the housing mix by tenure (Private Sale, Social Rent/London Affordable Rent, Shared Ownership).

---

## Item 5. New Towns Taskforce report (2025): printed page numbers confirmed

File: `data/literature/policy_commons_wos_2026/MHCLG_New_Towns_Taskforce_Final_Report_2025.pdf` (135 PDF pages). In this section, **printed page = PDF page − 15**. This was checked on each page against the printed folio and the embedded page label.

| PDF page | Printed page | Content |
|---|---|---|
| 75 | **60** | "Thamesmead Waterfront" profile opens: "… an expansive 100 hectare brownfield site with capacity for 15,000 homes." |
| 76 | **61** | Affordability and delivery: "median house prices being 10.09 times median earnings in Greenwich in 2024"; "in Greenwich the average house price is £477,000 compared to £290,000 nationally (May 2025), and average private monthly rent is £1,873, compared to £1,334 nationally."; "The majority of the site is held by only one landowner (Peabody, who are delivering the project as part of a Joint Venture with Lendlease and The Crown Estate)."; "scope for up to 7,500 additional homes" |
| 77 | **62** | DLR condition: "If selected as a new town, there would need to be confirmed government support for the DLR extension before it can move forward to delivery. Without this being the case, Thamesmead Waterfront's opportunity cannot be realised." |
| 87 | **72** | "Recommendation 6: New towns should provide a diverse range of high-quality housing, with a range of housing types and tenures to suit the needs of a balanced community. This should include a minimum target of 40% affordable housing, of which at least half to be available for social rent." |
| 129 | 114 | Recommendation 6 repeated in the summary list of recommendations |

So the Waterfront passages are **pp. 60–62** (PDF pp. 75–77), and the existing "p. 72" citation for Recommendation 6 is the **printed** page (PDF p. 87). Workbook `N_Case_facts` row "Taskforce 2025 pp. 60-61 (check printed page)" can be marked confirmed as pp. 60–61. I did not edit it; it is a hand-maintained tab for the main agent. The Taskforce text says nothing about affordable housing at the Waterfront specifically.

Source oddity: footnote 119 on p. 61 reads "ONS, Average House prices and rents: Cambridge, May 2025" but supports Greenwich figures. It looks like a drafting error in the report; flag it if the figures are quoted.

---

## Remaining gaps

1. **LAR 2026-27**: no official figure exists. Any 2026-27 value would be derived from the 2022-23 benchmarks plus Rent Standard limits; the rent policy statement and the annual limit notices were not downloaded.
2. **GLA Stage 2 report / Mayor's decision** (2021/0853/S2): not public on london.gov.uk or the Bexley portal. Next steps: email the GLA planning team, or make an EIR request for the Stage 2 report and decision letter. The Stage 1 report GLA/0692/S1/01 (10 Aug 2021) was also not obtained. It may sit in the Bexley portal's consultee comments, which are not listed under Documents.
3. **Greenwich "separate allocations policies for applicants with priority from regeneration areas"** (s. 9.7) were not located.
4. **Bexley ward map PDF** was not saved. The ward is confirmed from the planning portal and the ONS code record.
5. **OCR checks**: all s106, landlord-offer and committee-report quotations are OCR and need checking against the PDFs. Schedule 2 (Viability Review, 78 pp.) and Appendix B were downloaded but not OCR'd.
6. No UCL library access is needed for any of these items.
