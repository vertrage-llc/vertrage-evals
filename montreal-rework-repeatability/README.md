# Montreal rework claim (synthetic): repeatability of AI claim assessment

The same claim was assessed 3 times by Claude and 3 times by Vertrage, from the same files and with no other information. The claim is synthetic, so no decision on it exists, and the study compares the 6 results with each other only.

## Claim

- **Project:** MTL-1, a 1 GW data center campus in Montreal, Canada (fictional).
- **Parties:** Mont-Royal Digital Infrastructure L.P. (owner) and Laurentian Mission-Critical Constructors Inc. (contractor), under an EPC Agreement of 1 March 2027 (fictional).
- **Claim:** CL-007 of 5 July 2028, CAD 3,000,000 for rework of the Cluster 1 liquid cooling piping and for overtime, with no extension. The owner changed the rack cooling interface (Reference Architecture Rev. C) after the piping was partly installed, and directed overtime to keep the target date.
- **Outcome:** none. Vertrage's team wrote the claim and the contract to test claim assessment.

## Contents

| Folder or file | Contents |
|---|---|
| [`files/`](files/) | The 2 files given to both systems: the EPC Agreement and the claim, with the SHA-256 of each |
| [`prompt.txt`](prompt.txt) | The prompt given to Claude, unchanged |
| [`claude/`](claude/) | Claude's 3 answers, as returned |
| [`vertrage/`](vertrage/) | Vertrage's 3 reports |

## Results

| Measure | Vertrage | Claude |
|---|---|---|
| Same recommendation in all 3 runs | Yes, accept in part | Yes, accept in part |
| Same cost to pay now in all 3 runs | Yes, CAD 1,823,995 | No, CAD 298,099 to 1,687,320 |
| Same findings in all 3 runs | Yes | Yes |

### Run by run

✓ means the run made the finding.

| | Vertrage 1 | Vertrage 2 | Vertrage 3 | Claude 1 | Claude 2 | Claude 3 |
|---|---|---|---|---|---|---|
| The design change is a Change the owner pays for | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Labor of weeks 28 to 35 is dated after the claim, so it is not yet due | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| The overtime was directed, so its premium is payable | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Rates and mark-ups follow the contract's rate schedule | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Recommendation | Accept in part | Accept in part | Accept in part | Accept in part | Accept in part | Accept in part |
| Cost to pay now (CAD) | 1,823,995.20 | 1,823,995.20 | 1,823,995.20 | 997,620.80 | 1,687,320.00 | 298,099.20 |

### Where the runs differ

- **Claude** agreed on the findings but not on what to pay now. Each run paid a different set of the claim's priced items: run 1 the items fixed by contract rates, measured quantities, or completed time sheets; run 2 the unit-rate and vendor items; run 3 only the labor booked in weeks 26 and 27.
- **Vertrage** gave the same amounts in all 3 runs: CAD 1,823,995.20 to pay now, and CAD 1,823,995.20 to CAD 1,985,419.20 as the cost the evidence supports. The CAD 161,424 between the two is the difference between the claim's two calculations of the same cost, which each report asks the contractor to explain. The runs differ on one item, the CAD 76,200 of third-party re-inspection fees. Run 2 rejects it as a cost the contract does not pay; runs 1 and 3 hold it as dated after the claim. The amount to pay now is the same.

## Running the Claude assessment again

1. Download the 2 files in [`files/`](files/). Compare their SHA-256 with the table there.
2. In the Claude app (claude.ai), start a new chat with these settings:
   - model Claude Opus 5.5, effort High;
   - memory off;
   - connectors off.
3. Attach the 2 files as they are, and send the text of [`prompt.txt`](prompt.txt) unchanged as the message.
4. For another run, start another new chat and repeat step 3.

The original runs:
- **Date:** 4 December 2026. The 3 runs were sent at 8:22, 8:23, and 8:24 pm EST, and each answered in 4 to 6 minutes.
- **Prompt:** SHA-256 `66a95fdcb0c3d00a…` (the full value is given by `shasum -a 256 prompt.txt`).

## Vertrage runs

Vertrage assessed the same 2 files 3 times on 9 December 2026, with Release 2.33 and two test fixes that are not yet in a release (commit af5d14dd):

- the test of concurrent days in time-related cost leaves directed overtime out;
- the test of the pricing basis asks about the unit only.

The reports are in [`vertrage/`](vertrage/). Each report's title ends with the run's number in the study (CL-007-21 to CL-007-23 are runs 1 to 3 here). Vertrage's reports call the owner "the Company".

## Limits

- **No decision.** The claim is synthetic, so no decision on it exists. The results show whether each system agrees with itself, not whether it is right.
- **Written by Vertrage's team.** Vertrage's team wrote the claim and the contract.
- **One version.** The fixes are not yet in a release, so the Vertrage runs cannot be repeated on Release 2.33 alone.

## Sources

The 2 files were written by Vertrage's team and are marked "SYNTHETIC". [`files/README.md`](files/README.md) lists them with their SHA-256.
