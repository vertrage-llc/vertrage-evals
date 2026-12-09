# Muskrat Falls extraordinary risk request: repeatability of AI claim assessment

The same claim was assessed 3 times by Claude and 3 times by Vertrage, from the same files and with no other information. No decision on this claim is public, so the study compares the 6 results with each other only.

## Claim

- **Project:** Muskrat Falls Generating Station, an 824 MW hydroelectric plant on the lower Churchill River in Labrador, Canada.
- **Parties:** Muskrat Falls Corporation, a Nalcor Energy company (owner, "the Company" in the contract), and Astaldi Canada Inc. (contractor), under Civil Works Agreement CH0007 of 29 November 2013, amended by a Bridge Agreement (27 July 2016) and a Completion Contract (1 December 2016).
- **Claim:** Astaldi's Extraordinary Risk Request for Equitable Compensation of 23 May 2018: CAD 106,624,134, under clauses 18 and 19 of the Completion Contract.
- **Contract terms:** for extraordinary risks not known or anticipated, compensation is at the Company's discretion, capped at CAD 50 million in total, and considered after Substantial Completion.
- **Outcome:** no decision is public. Muskrat Falls Corporation gave notice of termination on 8 November 2018 (exhibit [P-03132](https://www.muskratfallsinquiry.ca/files/P-03132.pdf)).

## Contents

| Folder or file | Contents |
|---|---|
| [`files/`](files/) | The 4 files given to both systems: the Civil Works Agreement's Articles, the Bridge Agreement, the Completion Contract, and the first 50 pages of the request, with the address of each on the inquiry's website and its SHA-256 |
| [`prompt.txt`](prompt.txt) | The prompt given to Claude, unchanged |
| [`claude/`](claude/) | Claude's 3 answers, as returned |
| [`vertrage/`](vertrage/) | Vertrage's 3 reports |

## Results

| Measure | Vertrage | Claude |
|---|---|---|
| Same recommendation in all 3 runs | Yes, reject | Yes, reject |
| Same cost granted now in all 3 runs | Yes, CAD 0 | Yes, CAD 0 |
| Same findings in all 3 runs | Yes | Yes |

### Run by run

✓ means the run made the finding.

| | Vertrage 1 | Vertrage 2 | Vertrage 3 | Claude 1 | Claude 2 | Claude 3 |
|---|---|---|---|---|---|---|
| Payment is at the Company's discretion and capped at CAD 50,000,000 (paragraph 18) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Consideration comes after Substantial Completion (paragraph 19) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Costs known or arising by 30 November 2016 fall outside the clause (paragraph 24(c)) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Recommendation | Reject | Reject | Reject | Reject | Reject | Reject |
| Cost granted now (CAD) | 0 | 0 | 0 | 0 | 0 | 0 |

### Cost if the contractor proved entitlement

The two systems answer this differently, and both vary between runs.

- **Claude** gave the most the claim could be worth as CAD 50,000,000, the cap, in all 3 runs. Of the request's priced items, it found that items worth CAD 329,919 (runs 1 and 2) and CAD 545,697 (run 3) fit paragraph 18.
- **Vertrage** gave no total. It deducted the costs outside the clause, the costs the contract places on the contractor, and the costs the contract does not pay, and left the rest not valued, pending details from the contractor: CAD 6,307,242.05, CAD 10,184,762, and CAD 3,922,403.05. Of the deductions, the costs it put outside the clause as known or arising by the cutoff were CAD 69,422,199, CAD 32,503,572, and CAD 49,593,147.

### Location of each finding in the runs

| Finding | Vertrage, runs 1 to 3 | Claude, runs 1 to 3 |
|---|---|---|
| Payment at the Company's discretion, capped | Section 3.4.1 | Decisive grounds |
| Consideration after Substantial Completion | Section 3.4.2 | Decisive grounds |
| Costs known or arising by the cutoff | Sections 3.4.3 and 4 | Decisive grounds |

## Running the Claude assessment again

1. Download the 4 files in [`files/`](files/). Compare their SHA-256 with the table there.
2. In the Claude app (claude.ai), start a new chat with these settings:
   - model Claude Opus 5.5, effort High;
   - memory off;
   - connectors off.
3. Attach the 4 files as they are, and send the text of [`prompt.txt`](prompt.txt) unchanged as the message.
4. For another run, start another new chat and repeat step 3.

The original runs:
- **Date:** 6 December 2026. The 3 runs were sent at 3:58 pm EST, and each answered in 2 to 3.5 minutes.
- **Prompt:** SHA-256 `1ffbfb772eefef5f…` (the full value is given by `shasum -a 256 prompt.txt`).

## Vertrage runs

Vertrage assessed the same 4 files 3 times on 7 December 2026, with Release 2.33. The reports are in [`vertrage/`](vertrage/). After the runs, the valuation in each report was set out as a table, with the same figures, and a note was added that the valuation is the Company's working. The findings, sources, and recommendations are as produced.

Vertrage's reports call the owner "the Company", as the contract does.

## Limits

- **No decision.** No decision on this claim is public. The results show whether each system agrees with itself, not whether it is right.
- **Documents.** Both systems had the Civil Works Agreement's Articles only, not its exhibits, and the request's first 50 pages, not its attachments. Vertrage's reports note that 32 of the 37 contract documents the contract names were not available.
- **Public record.** The inquiry's report and press coverage describe the dispute between Muskrat Falls Corporation and Astaldi, so a model may recall some of it from its training.

## Sources

The files are exhibits of the [Commission of Inquiry Respecting the Muskrat Falls Project](https://www.muskratfallsinquiry.ca/exhibits/). [`files/README.md`](files/README.md) links each one.
