# PLX-1235: Service-Line Identity and Branching – DEV Test Cases

| | |
|---|---|
| **JIRA** | PLX-1235 – service-line identity for `claim_payment_service_line_gross` |
| **Requirements** | `Service_Line_Identity_Strategy_Gross.docx` ("Strategy") and `Serviceline branching logic_fingerprint.docx` ("Branching") |
| **Code reviewed** | Release 2.5 `gold/edi835/claim_payment_service_line_gross.ipynb`; DDL release 3.0 |
| **Test notebook** | `PLX-1235_test_notebook.ipynb` (read-only) |
| **Status** | Test cases and notebook ready, 28 Dec 2026. Not yet run in DEV |

## 1. What PLX-1235 changes

- **`claim_payment_service_line_id` is now a logical ID.** It stays the same for a service line across all versions of a claim. Before, it held the physical Silver ID.
- **The claim history is defined by `claim_sk`**, the lifecycle key of `claim_payment_summary_gross`. Only versions kept by that table are processed, and status 22 reversals are left out.
- **Each claim uses one of four branches**, the first one that fits its whole history:

| Branch | Used when, in every version of the claim | Line ID |
|---|---|---|
| 1 | The provider control numbers (LPCN) are complete, unique and the same | Hash of `claim_sk` + LPCN |
| 2 | The service fingerprint (code, date, absolute charge) is complete, unique and the same | Hash of `claim_sk` + fingerprint |
| 3 | The fingerprint plus line number is complete, unique and the same | Hash of `claim_sk` + fingerprint + line number |
| 4 | None of the above | Lines are matched version by version; a matched line reuses the earlier ID |

## 2. Test scope: Gold only

| Layer | Object | Changed? | In the tests |
|---|---|---|---|
| Gold | `claim_payment_service_line_gross` | Yes: new ID, `claim_sk`, 41 new columns | **Under test** |
| Gold | `claim_payment_service_line_adjustment_gross`, `claim_payment_service_line_remark_gross` | Yes: logical ID from the parent, new `claim_payment_service_id` | **Under test** |
| Work | `claims_wrk.tmp_payment_service_line_gross_identity_assignment` | Yes: branch, status and method per line | **Under test** |
| Gold | `claim_payment_summary_gross` | No (other tickets) | Reference for versions, `claim_sk`, `claim_payment_id` |
| Silver | `claim_payment_services`, `_claimlevel`, `_header`, `_service_adjustment`, `_service_remark` | **No** | Input only |
| Semantic | `fact_denial_*_gross` | Changed under other tags (`FACT-GRAIN-SERVICE-ID`, `FACT-SERVICE-ID`) | Not covered |

No Silver notebook or table was changed for PLX-1235, so there are no Silver test cases. Silver is only **read**, in TC20 to TC33. The identity uses fields that Gold does not store, such as the LPCN, so the IDs cannot be verified from Gold alone.

Synthetic claims of PLX-1143, PLX-1146 and PLX-1085 are left out, because they were written straight into Gold.

## 3. Findings from the code review

These came up before any DEV run. The notebook measures each of them.

| # | Finding | Effect | Test |
|---|---|---|---|
| 1 | **Seconds are dropped from the version time.** The code cuts GS05 to four digits (`lpad(gs05_time, 4)`), so 10:00:59 becomes 10:00:00. The claim summary fixed the same problem on 24 Dec (D02-GS05-TIMESTAMP); this notebook did not | `version_timestamp` differs from the claim summary. In Branch 4, two versions within one minute count as simultaneous, so a new line can become PROVISIONAL or a different ID can be chosen | TC22, TC33, U24. **U24 already fails** on the current code |
| 2 | **Masked or placeholder LPCNs are used as real values.** The Strategy (section 3) says to treat them as missing; the code only trims and upper-cases | Two different services with the LPCN `XXXX` can get the same ID | TC30, U25 (CHECK) |
| 3 | **Example G gives another method name than the code.** Document: `AMBIGUOUS_HISTORICAL_FINGERPRINT`; code: `DUPLICATE_NOT_REGISTERED` | None on the IDs: both are REVIEW with separate IDs. Correct the document or the code | U18 (CHECK) |
| 4 | **The bundle copy in Git does not contain PLX-1235** (`bundle_claims_edi835/.../claim_payment_service_line_gross.ipynb`) | A deployment from the bundle would install the old logic | None; check before deployment |

## 4. Test cases (60)

### 1. Structure and keys

| ID | Scenario | Layer and table | Validation | Expected outcome | Source |
|---|---|---|---|---|---|
| **TC01** | New PLX-1235 columns exist with the expected types | Gold: `claim_payment_service_line_gross`, `claim_payment_service_line_adjustment_gross`, `claim_payment_service_line_remark_gross` | Compare the table schemas with the release 3.0 DDL: 41 new parent columns, and `claim_payment_service_id` on both child tables | No missing column, no wrong type | DDL release 3.0 |
| **TC02** | Key columns are never null or blank | Gold: `claim_payment_service_line_gross`, `claim_payment_service_line_adjustment_gross`, `claim_payment_service_line_remark_gross` | Find rows with a null or blank key column in each table | 0 rows | Strategy C, 6.13.5 |
| **TC03** | One row per physical ID in each table | Gold: `claim_payment_service_line_gross`, `claim_payment_service_line_adjustment_gross`, `claim_payment_service_line_remark_gross` | Group by `claim_payment_service_id`, by adjustment ID and by remark ID | 0 duplicates | Strategy C, 9 |
| **TC04** | Logical line IDs are 64-character lowercase hex and differ from the physical ID | Gold: `claim_payment_service_line_gross`, `claim_payment_service_line_adjustment_gross`, `claim_payment_service_line_remark_gross` | Check the pattern, and that `claim_payment_service_line_id` is not `claim_payment_service_id` | 0 rows; the old physical value is fully replaced | Branching 9.1; code |

### 2. Identity in Gold

| ID | Scenario | Layer and table | Validation | Expected outcome | Source |
|---|---|---|---|---|---|
| **TC05** | A logical line ID appears only once in a claim version | Gold: `claim_payment_service_line_gross` | Group by version and logical ID | 0 collisions | Strategy C; Branching 9.1 |
| **TC06** | A logical line ID never belongs to two claims | Gold: `claim_payment_service_line_gross` | Count distinct `claim_sk` per logical ID | 0 IDs with more than one `claim_sk` | Strategy C; Branching 9.1 |
| **TC07** | claim_sk and claim_payment_id equal the claim summary of the same version | Gold: `claim_payment_service_line_gross` vs `claim_payment_summary_gross` | Join on `claim_payment_claimlevel_id` and compare both keys. A difference can also mean that only the claim summary was reloaded | 0 differences | Strategy A, C |
| **TC08** | Only claim versions kept by the claim summary are present | Gold: `claim_payment_service_line_gross`, `claim_payment_service_line_adjustment_gross`, `claim_payment_service_line_remark_gross` vs `claim_payment_summary_gross` | Look for versions in the three tables that the claim summary does not have | 0 versions | Strategy A, 8 |
| **TC09** | No reversal versions (status 22) | Gold: `claim_payment_service_line_gross`, `claim_payment_service_line_adjustment_gross`, `claim_payment_service_line_remark_gross` vs `claim_payment_summary_gross` | Check the status on the line and on the claim summary version | 0 rows | Strategy A (GROSS-EXCLUDE-22) |

### 3. Child tables

| ID | Scenario | Layer and table | Validation | Expected outcome | Source |
|---|---|---|---|---|---|
| **TC10** | Every adjustment row carries the logical ID and version of its parent line | Gold: `claim_payment_service_line_adjustment_gross` vs `claim_payment_service_line_gross` | Join on the physical `claim_payment_service_id`; compare logical ID and version | 0 orphans, 0 mismatches | Strategy A, C |
| **TC11** | Every remark row carries the logical ID and version of its parent line | Gold: `claim_payment_service_line_remark_gross` vs `claim_payment_service_line_gross` | Join on the physical `claim_payment_service_id`; compare logical ID and version | 0 orphans, 0 mismatches | Strategy A, C |
| **TC12** | Version plus logical ID leads each child row to exactly one parent line | Gold: `claim_payment_service_line_adjustment_gross`, `claim_payment_service_line_remark_gross` vs `claim_payment_service_line_gross` | The denial logic (PLX-1085, PLX-1146) joins this way. Count the parents found | Exactly 1 parent per child | Downstream use |

### 4. Identity assignment

| ID | Scenario | Layer and table | Validation | Expected outcome | Source |
|---|---|---|---|---|---|
| **TC13** | One valid assignment per physical line | Work: `tmp_payment_service_line_gross_identity_assignment` | One row per `claim_payment_service_id`; ID, branch and status filled; only documented values | 0 rows | Branching 7.5, 9.1 |
| **TC14** | A claim uses exactly one branch | Work: `tmp_payment_service_line_gross_identity_assignment` | Count distinct branches per `claim_sk` | 0 claims with more than one branch | Branching 1, 3 |
| **TC15** | Gold and the assignment hold the same IDs | Gold: `claim_payment_service_line_gross` vs work: `tmp_payment_service_line_gross_identity_assignment` | Full join on the physical ID for the claims in the assignment; compare logical ID and `claim_sk` | 0 differences, nothing missing on either side | Branching 7.8, 9.2 |
| **TC16** | Match method, status and chronology form a documented combination | Work: `tmp_payment_service_line_gross_identity_assignment` | Compare each combination with the documented list | 0 undocumented combinations | Strategy 6.5 to 6.11; Branching 7.6 |
| **TC17** | The payment / reversal override changed nothing | Work: `tmp_payment_service_line_gross_identity_assignment` | Look for overridden rows | 0 rows, because status 22 versions are removed first | Branching 8 |
| **TC18** | Branches 1 to 3: every line ID is present in every version of the claim | Gold: `claim_payment_service_line_gross`, work: `tmp_payment_service_line_gross_identity_assignment` | Compare the versions per logical ID with the versions of the claim | 0 IDs missing from a version | Strategy 2; Branching 3 |
| **TC19** | Line IDs stay the same when the payer or claim_payment_id changes | Gold: `claim_payment_service_line_gross` vs `claim_payment_summary_gross`, work: `tmp_payment_service_line_gross_identity_assignment` | As TC18, only for claims whose versions have different payers or claim payment IDs | 0 IDs missing from a version | Strategy A; Branching 10 (G-P1) |

### 5. Reproduction from the source

| ID | Scenario | Layer and table | Validation | Expected outcome | Source |
|---|---|---|---|---|---|
| **TC20** | Every in-scope source line is in Gold, and nothing else | Gold: `claim_payment_service_line_gross` (input: Silver `claim_payment_services`) | Full join of the source lines (versions kept by the claim summary, not status 22) to Gold. Lines that arrived after the last Gold load are marked; they only need a Gold run | 0 missing, 0 extra | Strategy C, 10 |
| **TC21** | Copied values equal the source | Gold: `claim_payment_service_line_gross` (input: Silver `claim_payment_services`) | Compare procedure, revenue and drug codes, modifiers 1 to 8, charge, paid, service date and line number | 0 differences | Strategy C |
| **TC22** | version_timestamp and production_date equal the source header | Gold: `claim_payment_service_line_gross` (input: Silver `claim_payment_header`) | Rebuild the time from GS04 and GS05 with hours, minutes and seconds, as the claim summary does since 24 Dec | 0 differences | DDL comment (gs04_date + gs05_time) |
| **TC23** | Every source adjustment of a Gold line is present once with the same values | Gold: `claim_payment_service_line_adjustment_gross` (input: Silver `claim_payment_service_adjustment`) | Full join on the adjustment ID, for source rows with a group and a reason code | 0 missing, 0 extra, 0 different | Strategy C |
| **TC24** | Every source remark of a Gold line is present once with the same codes | Gold: `claim_payment_service_line_remark_gross` (input: Silver `claim_payment_service_remark`) | Full join on the remark ID, for source rows with a remark or NCPDP code | 0 missing, 0 extra, 0 different; no Gold remark without a code | Strategy C |
| **TC25** | The branch of every claim equals the independent calculation | Work: `tmp_payment_service_line_gross_identity_assignment` | Apply the qualification rules of Branches 1 to 4 to the source lines, in order | 0 claims with a different branch | Branching 3; Strategy 2 |
| **TC26** | Branch 1 line IDs equal the documented SHA-256 formula | Gold: `claim_payment_service_line_gross` (input: Silver `claim_payment_services`) | Recalculate the hash of LPCN + claim_sk + LPCN value from the source | 0 differences | Branching 4, 9.3 |
| **TC27** | Branch 2 line IDs equal the documented SHA-256 formula | Gold: `claim_payment_service_line_gross` (input: Silver `claim_payment_services`) | Recalculate the hash of FALLBACK + claim_sk + base fingerprint from the source | 0 differences | Branching 5, 9.3 |
| **TC28** | Branch 3 line IDs equal the documented SHA-256 formula | Gold: `claim_payment_service_line_gross` (input: Silver `claim_payment_services`) | Recalculate the hash of RESIDUAL_FALLBACK_PLUS_SERVICE_LINE_NUMBER + claim_sk + base fingerprint + SLN from the source | 0 differences | Branching 6, 9.3 |
| **TC29** | Branch 4 line IDs come from a line of the same claim with the right token | Gold: `claim_payment_service_line_gross`, work: `tmp_payment_service_line_gross_identity_assignment` | Each ID must equal the hash of `claim_sk`, token and service ID of a line of the claim. Origin, new, provisional and review lines must use their own service ID | 0 IDs without a valid origin | Branching 7.3, 7.6; Strategy 6.7 |
| **TC30** | Placeholder LPCN values are not used as identity | Gold: `claim_payment_service_line_gross` (input: Silver `claim_payment_services`) | Find Branch 1 lines whose LPCN is only X, 0, 9 or punctuation, or a word such as NONE, NA or UNKNOWN. The strategy treats these as missing; the code only trims and upper-cases | 0 lines. Otherwise CHECK: agree the list of placeholder values | Strategy 3 |
| **TC31** | Line IDs did not change between two Gold loads | Gold: `claim_payment_service_line_gross`, two Delta versions | For claims with the same `claim_sk` and the same lines in both versions, compare the IDs. Runs only when `BASELINE_VERSION` is set | 0 changed IDs | Branching 9.1 (rerun differences) |
| **TC32** | Replaying the code on the same lines gives the IDs stored in Gold | Gold: `claim_payment_service_line_gross` (input: Silver) | Run the identity code again on the DEV lines and compare every ID | 0 differences: same input, same IDs | Branching 9.1 |
| **TC33** | Dropping the seconds of the version time does not change Branch 4 results | Gold: `claim_payment_service_line_gross`, Branch 4 (input: Silver) | Run Branch 4 twice, with the time as coded (hours and minutes) and with the full GS05 time. Compare ID, status and chronology | 0 differences | Branching 7.1; Strategy 6.3 |

### 6. Edge cases (in memory)

| ID | Scenario | Layer and table | Validation | Expected outcome | Source |
|---|---|---|---|---|---|
| **U01** | Branch 1: same LPCNs in another order, with spaces and lower case | Identity code of `claim_payment_service_line_gross` (no table) | Two versions; AB-10 and AB-20 swap position | Branch 1; the ID follows the LPCN and equals the formula | Branching 10 (B1-P1) |
| **U02** | A blank LPCN on one line: Branch 1 is not used | Identity code of `claim_payment_service_line_gross` (no table) | One of four lines has no LPCN | Branch 2 for the whole claim; IDs reused | Branching 10 (B1-N1) |
| **U03** | The same LPCN on two lines of a version: Branch 1 is not used | Identity code of `claim_payment_service_line_gross` (no table) | Duplicate LPCN, different charges | Branch 2; the two lines keep separate IDs | Branching 10 (B1-N2) |
| **U04** | The LPCN changes between versions: Branch 1 is not used | Identity code of `claim_payment_service_line_gross` (no table) | K1 becomes K9 on the same service | Branch 2; ID reused | Branching 4 (negative tests) |
| **U05** | Branch 2: positive and negative charge give the same ID | Identity code of `claim_payment_service_line_gross` (no table) | Charge 100 and -100; the line number changes | Branch 2; one ID, equal to the formula | Branching 10 (B2-P1) |
| **U06** | Branch 3: identical services told apart by line number | Identity code of `claim_payment_service_line_gross` (no table) | The same service twice, lines 48 and 50 in both versions | Branch 3; the ID follows the line number and equals the formula | Branching 10 (B2-N1, B3-P1) |
| **U07** | Same line number but another charge: Branch 3 is not used | Identity code of `claim_payment_service_line_gross` (no table) | One of two identical services changes its charge | Branch 4 for the whole claim | Branching 10 (B3-N1) |
| **U08** | Identical services without a line number: Branch 3 is not used | Identity code of `claim_payment_service_line_gross` (no table) | Line number missing on both lines | Branch 4; two separate IDs | Branching 10 (B3-N2) |
| **U09** | Branch 4: one line kept, one line added | Identity code of `claim_payment_service_line_gross` (no table) | The kept line changes its line number; a new service appears | The kept line reuses its ID; the other is NEW_SERVICE_LINE | Branching 7.4 (Example A) |
| **U10** | Branch 4: a modifier disappears | Identity code of `claim_payment_service_line_gross` (no table) | GP in version 1, no modifier in version 2 | ID reused through the base fingerprint | Branching 7.4 (Example B) |
| **U11** | Branch 4: identical services told apart by LPCN | Identity code of `claim_payment_service_line_gross` (no table) | Two identical lines swap position; a third line is added | The IDs follow the LPCN | Branching 7.4 (Example C) |
| **U12** | Branch 4: only the line number matches | Identity code of `claim_payment_service_line_gross` (no table) | Service and charge change on line 7 | ID reused through the line number | Branching 7.4 (Example D) |
| **U13** | Branch 4: a line disappears and comes back | Identity code of `claim_payment_service_line_gross` (no table) | The line is in versions 1 and 3, not in 2 | Version 3 reuses the ID of version 1 | Branching 7.4 (Example E) |
| **U14** | Branch 4: a line comes back without its modifier | Identity code of `claim_payment_service_line_gross` (no table) | As U13, but modifier GP is missing in version 3 | ID reused through the base fingerprint | Strategy 6.5 (rule 6) |
| **U15** | Branch 4: a new unique line in a version with the same time | Identity code of `claim_payment_service_line_gross` (no table) | Versions 2 and 3 have the same date and time | PROVISIONAL; the other lines keep their IDs | Branching 7.4 (Example F) |
| **U16** | Branch 4: same time, unique only through the modifier | Identity code of `claim_payment_service_line_gross` (no table) | Two new lines that differ only in the modifier | Both PROVISIONAL with separate IDs | Strategy 6.8 (Example B) |
| **U17** | Branch 4: same time, two identical new lines | Identity code of `claim_payment_service_line_gross` (no table) | Nothing tells the two lines apart | Both REVIEW with separate IDs | Branching 10 (B4-N1) |
| **U18** | Branch 4: two identical lines in both versions, no LPCN, new line numbers | Identity code of `claim_payment_service_line_gross` (no table) | The two pairs cannot be linked safely | REVIEW with separate IDs. Example G names the method AMBIGUOUS_HISTORICAL_FINGERPRINT | Branching 7.4 (Example G) |
| **U19** | Branch 4: one line, two possible earlier lines | Identity code of `claim_payment_service_line_gross` (no table) | Two identical lines in version 1, one in version 2 | REVIEW with its own ID | Strategy 6.13.2 |
| **U20** | Branch 4: the only matching earlier ID is already taken | Identity code of `claim_payment_service_line_gross` (no table) | The second line equals the first except for a new modifier | REVIEW with its own ID; no collision | Strategy 6.9 |
| **U21** | Branch 4: exactly one earlier ID is still free | Identity code of `claim_payment_service_line_gross` (no table) | Two earlier lines with the same service, one already matched | The free ID is reused | Strategy 6.5 (rule 7) |
| **U22** | Service date missing: the service period start is used | Identity code of `claim_payment_service_line_gross` (no table) | Version 1 has only a period start with the same date | Branch 2; same ID | Branching 2.3 |
| **U23** | The revenue code comes before the procedure code | Identity code of `claim_payment_service_line_gross` (no table) | Version 2 adds a revenue code to the same procedure | The service component differs, so the claim goes to Branch 4 | Branching 2.2 |
| **U24** | Two versions within the same minute are ordered by their seconds | Identity code of `claim_payment_service_line_gross` (no table) | GS05 100001 and 100059; one new line in the later version | CONFIRMED_FORWARD_CHRONOLOGY and NEW_SERVICE_LINE | Branching 7.1; DDL comment |
| **U25** | A masked LPCN (XXXX) does not link two different services | Identity code of `claim_payment_service_line_gross` (no table) | The same masked LPCN on two different services | Branch 1 is not used, because a masked LPCN counts as missing | Strategy 3 |
| **U26** | The same line in two claims gets two IDs | Identity code of `claim_payment_service_line_gross` (no table) | Identical line, different `claim_sk` | Different IDs | Branching 9.1 |
| **U27** | The order of the input rows does not matter | Identity code of `claim_payment_service_line_gross` (no table) | Run all edge cases again with the rows in reverse order | Identical results | Branching 9.1 |

## 5. How to run the notebook

1. Open `PLX-1235_test_notebook.ipynb` in DEV and run all cells in order. It needs read access to `claims_gold`, `claims_silver` and `claims_wrk`, and writes nothing.
2. The provider is set to `Carlinville` in the first code cell.
3. For TC31, set `BASELINE_VERSION` to an earlier Delta version of `claim_payment_service_line_gross` that was loaded after PLX-1235. The TC31 cell lists the versions.
4. The Summary cells list all results. Four evidence cells (E1 to E4) follow, for the report.

| Status | Meaning |
|---|---|
| PASS | No discrepancy |
| FAIL | Discrepancies found; the cell shows up to 50 of them |
| CHECK | Code and document differ, or a decision is needed |
| NO DATA | DEV has no record for this scenario |
| NOT RUN | An optional input was not given |

**Reading the results**

- U24 fails until finding 1 is fixed. U18 and U25 show CHECK until findings 2 and 3 are decided.
- The assignment table is overwritten by every Gold run. After an incremental run, TC13 to TC19 and TC25 cover only the claims of that run; TC15 prints how many lines that is. TC20 to TC24, TC26 to TC28 and TC32 cover all Gold lines.
- TC07 or TC20 can fail only because the claim summary or Silver was loaded after the service lines. Run the Gold service-line load, then repeat the test.

## 6. Not covered

- **Write safety:** restoring the tables after a failed write, and stopping when the claim summary is behind. These need a forced failure, so they cannot be tested read-only.
- **The payment / reversal override:** it has no input in Gross. TC17 confirms that it changed nothing.

## 7. How the notebook was checked

It was run locally on small made-up tables that were filled by the live Gold code. On correct data, all tests passed except the expected results above. Defects were then added on purpose, such as a lost line, a wrong hash, a wrong branch, a duplicate and a reversal. Every test from TC01 to TC33 reported at least one of them. The edge cases U01 to U27 run the live code directly.
