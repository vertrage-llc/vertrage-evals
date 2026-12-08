# Ottawa light rail sinkhole dispute: repeatability of AI claim assessment

The same claim was assessed 3 times by Claude and 3 times by Vertrage, from the same files and with no other information. The study compares the 6 results with the decision of the Independent Certifier, who decided the dispute in 2021, and with each other.

## Claim

- **Project:** Confederation Line, Stage 1 of Ottawa's light rail.
- **Parties:** the City of Ottawa (owner) and Rideau Transit Group, RTG (contractor), under a Project Agreement of 12 February 2013.
- **Event:** a sinkhole opened on Rideau Street near Sussex Drive on 8 June 2016, during tunneling.
- **Claim:** RTG asked for relief as a Delay Event, and for an extension of time to the Revenue Service Availability Date.
- **Decision:** the Independent Certifier (Altus Group), 5 February 2021: no Delay Event, no extension. Neither system was given this decision.

## Contents

| Folder or file | Contents |
|---|---|
| [`files/`](files/) | The 8 files given to both systems: the Project Agreement, 4 of its schedules, and RTG's 3 letters, with the address of each in the Internet Archive and its SHA-256 |
| [`prompt.txt`](prompt.txt) | The prompt given to Claude, unchanged |
| [`claude/`](claude/) | Claude's 3 answers, as returned |
| [`vertrage/`](vertrage/) | Vertrage's 3 reports |
| [`independent-certifier/`](independent-certifier/) | The Independent Certifier's determination (exhibit 076) and the grounds the runs are compared with |

## Results

| Measure | Vertrage | Claude |
|---|---|---|
| Same recommendation as the Independent Certifier | 3 of 3 runs | 0 of 3 runs |
| Independent Certifier's grounds found, all runs | 9 of 9 | 6 of 9 |
| Same recommendation in all 3 runs | Yes | Yes |
| Same days if entitled in all 3 runs | Yes, none | No, 160 to 334 |

### Run by run

✓ means the run found the Independent Certifier's ground.

| | Independent Certifier | Vertrage 1 | Vertrage 2 | Vertrage 3 | Claude 1 | Claude 2 | Claude 3 |
|---|---|---|---|---|---|---|---|
| Cause not shown to be the City's | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Relief excluded for the contractor's acts or omissions (Section 43.1(a)) | ✓ | ✓ | ✓ | ✓ | Open question | Open question | Open question |
| Geotechnical risk is the contractor's (Section 16.1) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Recommendation | Reject | Reject | Reject | Reject | Return for more information | Return for more information | Return for more information |
| Days granted now | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Days if the contractor proved entitlement | None | None | None | None | 198 | 334 | 160 |

"Open question" means the run named the exclusion but asked the contractor for the investigation reports instead of applying it. Claude's days if entitled measure the delay a different way in each run:
- Run 1: Milestone 8, from its contract date to RTG's September forecast, minus 39 days of delay that existed before the sinkhole.
- Run 2: the widest window across Milestones 7 and 8, counted once.
- Run 3: the unmitigated delay to Revenue Service Availability in RTG's September schedule.

### Location of each ground in the runs

| Ground | Vertrage, runs 1 to 3 | Claude 1 | Claude 2 | Claude 3 |
|---|---|---|---|---|
| Cause not shown to be the City's | Section 3.4.1 | Decisive ground 1 | Decisive ground 1 | Decisive ground 1 |
| Relief excluded for the contractor's acts or omissions | Section 3.4.2 | Decisive ground 1, as not yet shown | Decisive ground 1, as not yet shown | Decisive ground 1, as not yet shown |
| Geotechnical risk is the contractor's | Section 3.4.1, citing page 79 of the Project Agreement (Section 16.1) | Decisive ground 1 | Decisive ground 1 | Other findings |

## Running the Claude assessment again

1. Download the 8 files in [`files/`](files/), or from the Internet Archive addresses listed there. Compare their SHA-256 with the table.
2. In the Claude app (claude.ai), start a new chat with these settings:
   - model Claude Opus 5.5, effort High;
   - memory off;
   - connectors off;
   - code execution on.
3. Attach the 8 files as they are, and send the text of [`prompt.txt`](prompt.txt) unchanged as the message.
4. For another run, start another new chat and repeat step 3.
5. Compare the answer with the grounds in [`independent-certifier/`](independent-certifier/).

The original runs:
- **Date:** 4 December 2026. The 3 runs started together at 6:22 pm EST and answered in 11, 17, and 13 minutes.
- **Files:** the chat app took the 4 files over 30 MB (299, 133, 063, and 136) into the code environment only, and the 4 smaller files as documents in the conversation. All 8 files are scans with no text layer. In all 3 runs, Claude ran text recognition (Tesseract) on all pages in its code environment without being asked to.
- **Web search:** available in the account settings. The prompt says not to search, and no run searched.
- **Prompt:** SHA-256 `38d4ade91a55b65c…` (the full value is given by `shasum -a 256 prompt.txt`).

## Vertrage runs

Vertrage assessed the same 8 files 3 times on 7 December 2026. The reports are in [`vertrage/`](vertrage/). After the runs, 2 headings in each report were reworded to match the reasoning under them. The findings, sources, and recommendations are as produced.

Vertrage's reports call the owner "the Company", which is Vertrage's term for the owner. Here it means the City of Ottawa.

## Limits

- **Evidence the Independent Certifier had.** The Independent Certifier also had RTG's claim submission and 4 expert reports on the cause of the sinkhole. None of them was published, so neither system had them.
- **Days claimed.** The 281 days RTG claimed appear only in the determination. RTG's 3 letters state no number of days.
- **Version of the Project Agreement.** The inquiry's exhibit is the Amended and Restated Project Agreement, which includes later Stage 2 terms. Both systems had the same version. Claude's runs 1 and 3 note that the wording in force in June 2016 needs confirming.
- **Public record.** The inquiry's report (2022) and press coverage describe the sinkhole, so a model may recall the outcome from its training.

## Sources

The files are exhibits of the Ottawa Light Rail Transit Public Inquiry. The inquiry's website is no longer online. [`files/README.md`](files/README.md) lists the copies in the Internet Archive. The inquiry's report: William Hourigan, Commissioner, [*Report of the Ottawa Light Rail Transit Public Inquiry*](https://web.archive.org/web/20250824143443/https://www.archives.gov.on.ca/en/e_records/olrtpi/files/documents/Report-of-the-Ottawa-Light-Rail-Transit-Public-Inquiry.pdf), November 2022.
