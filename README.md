# Construction retainage rules by state

Also published on [Hugging Face](https://huggingface.co/datasets/os-construction/construction-retainage-rules) and [Kaggle](https://www.kaggle.com/datasets/osconstruction/construction-retainage-rules-by-us-state); this repository is the canonical copy.

Statutory retainage (retention) caps and release deadlines for public and private construction in selected US states and federal (FAR) contracts, each with its citation and a link to the official text.

**General information, not legal advice.** Summaries are short and leave out exceptions. Only rules confirmed on the official source are listed: a state that is missing has not been verified yet. It doesn't mean the state has no rule.

- Retainage calculator with this table: **https://os.construction/resources/calculators/retainage**
- Data as of: checked 2026-11-12. Re-checked at least yearly.
- Files: [`data/retainage-rules.json`](data/retainage-rules.json) and [`data/retainage-rules.csv`](data/retainage-rules.csv)

| Jurisdiction | Scope | Rule | Citation |
| --- | --- | --- | --- |
| Federal (FAR) | Federal | Retainage only when the contractor has not made satisfactory progress, capped at 10% of the approved estimate and reducible near completion. Retained amounts are paid promptly onc… | [FAR 32.103; 52.232-5(e)](https://www.acquisition.gov/far/32.103) |
| California | Public | Retention capped at 5% of each payment and of the contract price, flowing down to subs, unless the awarding body finds before bid that the project is "substantially complex". | [Pub. Contract Code §7201(b)](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=PCC&sectionNum=7201) |
| California | Public | Retention released within 60 days after completion; the agency may withhold 150% of a disputed amount. The prime pays subs their share within 7 days of receiving it. | [Pub. Contract Code §7107](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=PCC&sectionNum=7107) |
| California | Private | For contracts entered into on or after January 1, 2026, retention is capped at 5% of each payment and of the contract price, flowing down to subs (SB 61). Exceptions: residential… | [Civ. Code §8811, §8812, §8814](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=8811) |
| Florida | Public | Public entities: no more than 5% of each progress payment. Does not apply to contracts of $200,000 or less. | [Fla. Stat. §255.078](http://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0200-0299/0255/Sections/0255.078.html) |
| Florida | Public | Local governments: no more than 5% of each progress payment on contracts over $200,000. The balance, including retainage, is due within 20 business days after the punch list is cr… | [Fla. Stat. §218.735(7)–(8)](http://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0200-0299/0218/Sections/0218.735.html) |
| Illinois | Public | Bonded local public works: no more than 10% until 50% complete, then no more than 5%; the same caps apply prime to sub. | [30 ILCS 550/1](https://www.ilga.gov/legislation/ilcs/documents/003005500K1.htm) |
| Illinois | Private | Up to 10% until 50% complete, then no more than 5%. Excludes contracts using public funds and residential buildings of 12 or fewer units. | [815 ILCS 603/20](https://www.ilga.gov/legislation/ilcs/documents/081506030K20.htm) |
| New York | Public | Municipal public works: no more than 5% of each progress payment (up to 10% only if performance and payment bonds are not required). At substantial completion, the balance less tw… | [Gen. Mun. Law §106-b](https://www.nysenate.gov/legislation/laws/GMU/106-B) |
| New York | Private | No more than 5% of the contract sum on private projects of $150,000 or more, flowing down to subs. Released within 30 days after final approval of the work, with interest if late. | [Gen. Bus. Law §756-c](https://www.nysenate.gov/legislation/laws/GBS/756-C) |
| Pennsylvania | Public | No more than 10% until 50% complete; then half the retained amount is returned (architect approval, satisfactory progress) and no more than 5% is held. Paid within 45 days after s… | [62 Pa.C.S. §3921(a), §3941(a)](https://www.palegis.us/statutes/consolidated/view-statute?txtType=HTM&ttl=62&div=0&chapter=39&section=21&subsctn=0) |
| Pennsylvania | Private | No percentage cap. Retainage is paid within 30 days after final acceptance; contractors pay subs within 14 days of receiving it. Excludes projects of 6 or fewer residential units. | [Contractor and Subcontractor Payment Act §9 (73 P.S. §509)](https://www.palegis.us/statutes/unconsolidated/law-information/view-statute?SESSYR=1994&SESSIND=0&ACTNUM=0007) |
| Texas | Public | No more than 10% on contracts under $5 million and 5% on $5 million or more (10% for dams). Not held after the work is complete, including the warranty period, except for a bona f… | [Gov't Code §2252.032](https://tcss.legis.texas.gov/resources/GV/htm/GV.2252.htm) |
| Arizona | Public | 10% of each estimate. At 50% complete, half the retention is paid on request if progress is satisfactory, and no more than 5% is kept from later payments. Paid within 60 days afte… | [A.R.S. §34-221(C)](https://www.azleg.gov/ars/34/00221.htm) |
| Arizona | Private | No percentage cap: the owner may withhold "a reasonable amount for retention". Paid within 7 days after the release-of-retention billing, submitted after substantial completion, i… | [A.R.S. §32-1182(D), (I)](https://www.azleg.gov/ars/32/01182.htm) |
| Colorado | Public | On contracts over $150,000, at least 95% of completed work is paid, so up to 5% is withheld until satisfactory completion and final acceptance. Final settlement within 60 days aft… | [C.R.S. §24-91-103(1)](https://content.leg.colorado.gov/sites/default/files/images/olls/crs2024-title-24.pdf) |
| Massachusetts | Public | Public building contracts: up to 5% of each periodic payment. The balance is due within 65 days after completion or substantial completion, less amounts for claims and unfinished… | [M.G.L. c.30 §39K](https://malegislature.gov/Laws/GeneralLaws/PartI/TitleIII/Chapter30/Section39K) |
| Massachusetts | Public | Public ways and public works: up to 5% of each periodic payment. Within 65 days after substantial completion, all but 1% of retainage is paid, less the cost of unfinished work. | [M.G.L. c.30 §39G](https://malegislature.gov/Laws/GeneralLaws/PartI/TitleIII/Chapter30/Section39G) |
| North Carolina | Public | No retainage if total project costs are under $150,000; otherwise no more than 5%. At 50% complete, with surety consent and satisfactory work, no further retainage. Released withi… | [G.S. 143-134.1(b1)](https://www.ncleg.gov/EnactedLegislation/Statutes/HTML/BySection/Chapter_143/GS_143-134.1.html) |
| Ohio | Public | Partial payments for labor are at least 96% of approved estimates, so no more than 4% is withheld on labor. Retainage on an accepted major portion is paid within 30 days; the bala… | [R.C. 153.12(A), 153.13](https://codes.ohio.gov/ohio-revised-code/section-153.12) |
| Ohio | Private | No statutory percentage cap. A contractor pays subcontractors their share of retainage within 10 days of receiving it, or sooner if the contract says so; late payment carries 18%… | [R.C. 4113.61(A)(3)](https://codes.ohio.gov/ohio-revised-code/section-4113.61) |
| Oregon | Public | Up to 5% of each progress payment. After 50% completion the agency may reduce or end retainage for satisfactory work, on written application with surety approval. Paid with final… | [ORS 279C.570(7)–(8)](https://www.oregonlegislature.gov/bills_laws/ors/ors279c.html) |
| Virginia | Public | At least 95% of the earned sum is paid when due, so no more than 5% is retained; this extends to subcontracts on public projects. The section sets no release deadline. | [Va. Code §2.2-4333](https://law.lis.virginia.gov/vacode/title2.2/chapter43/section2.2-4333/) |
| Washington | Public | Up to 5% of earned moneys is reserved as a trust fund. The contractor may ask to reduce it to 100% of the remaining work's value. Paid 60 days after all contract work is complete,… | [RCW 60.28.011](https://app.leg.wa.gov/RCW/default.aspx?cite=60.28.011) |

## Cite

os.construction (2026). *Construction retainage rules by state*. https://os.construction/resources/calculators/retainage. Data: github.com/os-construction/construction-retainage-rules. CC BY 4.0.

## About

Maintained by [os.construction](https://os.construction), construction software that keeps project management, project financials and company accounting on one record. This repository holds only the public reference data the website already publishes. The data is free to use under CC BY 4.0. Please credit "os.construction" and link to the source page.

Found an error, a newer amendment or a missing source? [Open an issue](../../issues/new) with the statute link. Corrections from contractors, credit managers and construction attorneys are welcome, and accepted corrections are credited in the changelog.
