# PLX-1235: Review of Lakshmi's Testing Against the 60 Test Cases

| | |
|---|---|
| **Reviewed** | `Lakshmi_Serviceline_Identity Testing.ipynb` (8 queries, run 24 Dec 2026) and `Lakshmi_Service_Line_Gross_QA_Validation_Summary_Final.xlsx` (15 validations, V01 to V15) |
| **Compared with** | `PLX-1235_Test_Cases.md` (60 test cases) |
| **Review date** | 28 Dec 2026 |

## 1. Conclusion

**Her testing does not yet cover all areas of PLX-1235.** It is reliable for what it covers: the results in the workbook match the outputs saved in her notebook. It covers completeness, branch counts and the Branch 1 selection. It does not check the ID values, the child tables, the copied values or the edge cases. Her workbook also says that this is a first round, with row-level checks and Branches 2 to 4 still open.

| Coverage | Test cases | Count |
|---|---|---|
| **Covered** | TC14, TC20 | **2** |
| **Partly covered** | TC03, TC08, TC09, TC13, TC15, TC18, TC25, TC26 | **8** |
| **Not covered** | 23 data tests and all 27 edge cases (U01 to U27) | **50** |

## 2. Already tested

### Covered

| Test case | What it checks | Her validation | Result |
|---|---|---|---|
| **TC14** | A claim uses exactly one branch | V04 | Branch claim counts add up to 173,993. Her Silver count gives the same number (174,014 less the 21 missing test claims) |
| **TC20** | Every in-scope source line is in Gold, and nothing else | V08, V09 | Row-level comparison by line ID. 22 Silver lines are missing from Gold; all are R3UT test claims loaded after the Gold run. All real lines are present |

### Partly covered

| Test case | What it checks | Her validation | Done | Still missing |
|---|---|---|---|---|
| **TC03** | One row per physical ID in each table | V08, V15 (counts) | Parent table only: Gold lines equal matched Silver lines, so no duplicates if the Silver IDs are unique | Direct duplicate check; adjustment and remark tables |
| **TC08** | Only claim versions kept by the claim summary are present | V08 (counts) | Parent table only: the counts leave no room for extra versions | Direct check; adjustment and remark tables |
| **TC09** | No reversal versions (status 22) | V08 (counts) | Parent table only: her Silver scope leaves out status 22 and the counts match | Direct check; adjustment and remark tables |
| **TC13** | One valid assignment per physical line | V03 | Every Gold line has one assignment with a valid branch | Null IDs and the resolution status values |
| **TC15** | Gold and the assignment hold the same IDs | V03 | Every Gold line is found in the assignment | Comparing the ID and `claim_sk` values; assignments that are not in Gold |
| **TC18** | Branches 1 to 3: every line ID is present in every version of the claim | V06, V07 (counts) | Branch 1 only: number of line IDs as expected for claims with several versions | Check per line ID; Branches 2 and 3 |
| **TC25** | The branch of every claim equals the independent calculation | V07 | Branch 1 against all others, recalculated from Silver; totals match | Comparison claim by claim; Branches 2, 3 and 4 |
| **TC26** | Branch 1 line IDs equal the documented SHA-256 formula | V07; V12 pending | The number of Branch 1 IDs matches (609,231) | Recalculating the ID of each line. She lists this as pending |

"Counts" means that totals were compared, not individual rows. Matching totals are good evidence, but they do not prove that each line has the right ID.

### Tested by her, outside the 60 cases

- **Totals against the design document** (V01, V02, V05): 690,708 lines, 688,267 line IDs and 173,993 claims, equal for every branch. The document's numbers come from the same Gold load, so this confirms the document, not the logic.
- **Load order and test data** (V10, V11, V13, V15): the R3UT test claims were added after the Gold run.
- **Claim summary row count** (V14): 47 fewer rows than in an earlier run, traced to fewer Silver versions.

## 3. Gaps

### Main gaps, by priority

| Priority | Gap | Test cases |
|---|---|---|
| High | **ID values.** No line ID was recalculated or compared row by row, in any branch | TC05, TC06, TC26 to TC29, TC32 |
| High | **Keys against the claim summary.** `claim_sk` and `claim_payment_id` not compared | TC07 |
| High | **Adjustment and remark tables.** Not validated; the denial logic depends on them | TC10, TC11, TC12, TC23, TC24 |
| High | **Branches 2, 3 and 4.** Selection not checked independently | TC25 (rest), TC16, TC29 |
| High | **Version time without seconds.** A defect found in the code review; its effect on DEV data is not measured | TC22, TC33, U24 |
| Medium | **IDs stay the same** when the payer or claim payment ID changes, and between two loads | TC19, TC31 |
| Medium | **Structure and copied values:** columns, null keys, ID format, codes, modifiers, amounts | TC01, TC02, TC04, TC21 |
| Medium | **Edge cases**, mainly Branch 4 rules that may not occur in DEV | U01 to U27 |
| Low | Placeholder control numbers; override not used | TC30, TC17 |

### Data tests not covered (23)

| Test case | What it checks | Note |
|---|---|---|
| **TC01** | New PLX-1235 columns exist with the expected types |  |
| **TC02** | Key columns are never null or blank |  |
| **TC04** | Logical line IDs are 64-character lowercase hex and differ from the physical ID |  |
| **TC05** | A logical line ID appears only once in a claim version |  |
| **TC06** | A logical line ID never belongs to two claims |  |
| **TC07** | claim_sk and claim_payment_id equal the claim summary of the same version | Listed as pending (V10, V12) |
| **TC10** | Every adjustment row carries the logical ID and version of its parent line | Rows were counted for Branch 1 (964,565) but not compared with anything |
| **TC11** | Every remark row carries the logical ID and version of its parent line | Rows were counted for Branch 1 (148,078) but not compared with anything |
| **TC12** | Version plus logical ID leads each child row to exactly one parent line |  |
| **TC16** | Match method, status and chronology form a documented combination |  |
| **TC17** | The payment / reversal override changed nothing |  |
| **TC19** | Line IDs stay the same when the payer or claim_payment_id changes |  |
| **TC21** | Copied values equal the source |  |
| **TC22** | version_timestamp and production_date equal the source header |  |
| **TC23** | Every source adjustment of a Gold line is present once with the same values |  |
| **TC24** | Every source remark of a Gold line is present once with the same codes |  |
| **TC27** | Branch 2 line IDs equal the documented SHA-256 formula | Counts match the design document only |
| **TC28** | Branch 3 line IDs equal the documented SHA-256 formula | Counts match the design document only |
| **TC29** | Branch 4 line IDs come from a line of the same claim with the right token | V05 confirms the Branch 4 counts only |
| **TC30** | Placeholder LPCN values are not used as identity |  |
| **TC31** | Line IDs did not change between two Gold loads |  |
| **TC32** | Replaying the code on the same lines gives the IDs stored in Gold |  |
| **TC33** | Dropping the seconds of the version time does not change Branch 4 results |  |

### Edge cases not covered (27)

| Test case | What it checks |
|---|---|
| **U01** | Branch 1: same LPCNs in another order, with spaces and lower case |
| **U02** | A blank LPCN on one line: Branch 1 is not used |
| **U03** | The same LPCN on two lines of a version: Branch 1 is not used |
| **U04** | The LPCN changes between versions: Branch 1 is not used |
| **U05** | Branch 2: positive and negative charge give the same ID |
| **U06** | Branch 3: identical services told apart by line number |
| **U07** | Same line number but another charge: Branch 3 is not used |
| **U08** | Identical services without a line number: Branch 3 is not used |
| **U09** | Branch 4: one line kept, one line added |
| **U10** | Branch 4: a modifier disappears |
| **U11** | Branch 4: identical services told apart by LPCN |
| **U12** | Branch 4: only the line number matches |
| **U13** | Branch 4: a line disappears and comes back |
| **U14** | Branch 4: a line comes back without its modifier |
| **U15** | Branch 4: a new unique line in a version with the same time |
| **U16** | Branch 4: same time, unique only through the modifier |
| **U17** | Branch 4: same time, two identical new lines |
| **U18** | Branch 4: two identical lines in both versions, no LPCN, new line numbers |
| **U19** | Branch 4: one line, two possible earlier lines |
| **U20** | Branch 4: the only matching earlier ID is already taken |
| **U21** | Branch 4: exactly one earlier ID is still free |
| **U22** | Service date missing: the service period start is used |
| **U23** | The revenue code comes before the procedure code |
| **U24** | Two versions within the same minute are ordered by their seconds |
| **U25** | A masked LPCN (XXXX) does not link two different services |
| **U26** | The same line in two claims gets two IDs |
| **U27** | The order of the input rows does not matter |

## 4. Notes on her open points

- **V10, outdated keys after the claim summary reload.** In her own output, all 181,501 real claim summary rows still have the 23 Dec 09:01 load time, before the Gold run at 11:35. Only the 25 R3UT rows were written later. So the risk for real claims looked low on 24 Dec. TC07 gives the proof.
- **V08, the 22 missing lines.** TC20 will show FAIL for these lines if the service-line load has not run since. They will be marked as arrived after the last Gold load.
- **V12 and next steps 2 to 4.** TC07 and TC26 cover her pending Branch 1 checks. The test notebook also covers most of her planned work on Branches 2 to 4, values and child tables, so it need not be built twice.

## 5. Recommended next steps

1. Run `PLX-1235_test_notebook.ipynb` in DEV **before** the next service-line load (updated 29 Dec). The identity assignment still holds all 690,708 lines; an incremental load would overwrite it with only the claims of that run. TC20 will show the 22 known lines.
2. Then run the service-line load and repeat TC20 and TC31. For TC31, set `BASELINE_VERSION` to the last table version before that load.
3. Use Lakshmi's workbook as supporting evidence for TC14 and TC20 in the final test report.
