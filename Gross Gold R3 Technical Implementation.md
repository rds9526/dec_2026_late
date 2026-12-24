# Gross Gold R3: Technical Implementation

**Target:** `dev_plexus.claims_gold.claim_payment_summary_gross_devtest`  
**Execution:** OCI AIDP / PySpark / Delta Lake  
**Scope:** CPID identity, claim lifecycle, REF*F8, two-stage reversal processing, Gold mappings, CAS adjustments and incremental processing.


## 1. Architecture and Processing Components


### 1.1 CPID MAIN/FALLBACK

**Entry point:** apply_claim_payment_id_key_logic(spark, parent_all, initialize_table_flag)
Called in the final run_pipeline() after reversal/duplicate exclusions.  
Inputs for each surviving physical claim version:  
- claim_payment_claimlevel_id (physical record ID)
- patient_control_number (PCN)
- payer_claim_control_number (PCCN)
- provider_name
- total_claim_charge_amount (billed amount)
- production_date and version_timestamp
- service_period_start and service_date from that version's Silver service lines
Implementation steps:  
- a. build_cpid_service_components() aggregates the service lines per physical ID.
service_date_component = COALESCE(MIN(service_period_start), MIN(service_date)).  
The earliest period start wins if any exists; otherwise earliest service date.  
- b. CPID_VERSIONS_SQL orders versions within PCN + normalized PCCN + normalized
provider by production_date, version_timestamp, physical ID (ascending, NULL last).  
- c. CPID_CHECK_SQL tests service-period-only versions against the first earlier
version with a service date and the same component; differing billed amounts  
trigger FALLBACK.  
- d. CPID_CLAIMS_SQL chooses a claim-wide key type:
- MAIN if every surviving version has a component, the billed check passes,
and no prior Gold FALLBACK state exists.  
- FALLBACK if any component is missing, the billed check fails, or the claim
was already FALLBACK in the previous Gold state (sticky FALLBACK).  
- e. CPID_KEYS_SQL computes:
MAIN: SHA256(PCN|normalized PCCN|normalized provider|service-date component)  
FALLBACK: SHA256(PCN|normalized PCCN|normalized provider|billed amount)  
- f. Old Gold state is read before replacement. Changed payment IDs are written
to claim_payment_id_mapping_gross_devtest; reconciliation anomalies are  
reported separately and do not modify the IDs.  
- g. Final Gold columns are claim_payment_id, claim_instance_key_type
('main' or 'fallback'), and service_date_component.  
Example: Two surviving versions share PCN=C100, PCCN=P100 and provider=CARLINVILLE.  
If both have valid service-date components, MAIN is used. If a later version  
has no component, the whole claim switches to FALLBACK. On later runs, a claim  
previously on FALLBACK does not return to MAIN.  

### 1.2 REF*F8 Claim Lifecycle

**Entry point:** r3_claim_history(spark, full, surviving)
Called after CPID generation. Uses complete impacted-PCN Silver claim-level  
and header history, including versions excluded by reversal matching.  
Implementation steps:  
- a. Read physical ID, PCN, provider, PCCN, original REF*F8 reference, status,
and source GS04/GS05 timestamp.  
- b. r3_norm() uppercases and removes whitespace from provider, PCCN and REF*F8.
- c. Identify predecessor candidates where current REF*F8 matches an earlier
PCCN for the same PCN and normalized provider.  
- d. Assign ref_f8_link_reason_code using the ordered conditions:
NULL (no reference), REVERSAL_ROW (status 22 with reference), MASKED,  
SELF_REFERENCE, OTHER_PATIENT, NOT_FOUND, LATER_PCCN, AMBIGUOUS, MATCHED.  
Current implementation checks GS timestamp for earlier predecessor.  
- e. Only MATCHED relationships form graph edges. The graph propagates the
earliest root PCCN through connected corrections, up to 100 iterations.  
- f. claim_sk is the SHA256 hash of PCN|normalized provider|root PCCN,
conditionally including CPID for independent unlinked root instances.  
There is NO separate claim_lifecycle_key column.  
- g. ref_f8_successor_ind='Y' for retained versions of a predecessor PCCN
referenced by a valid MATCHED successor; otherwise NULL.  
- h. ref_f8_reference_number stores the original REF*F8 source value.
Example: P200 references P100; P300 references P200. With the same PCN and  
provider and valid chronology, all three belong to one correction chain and  
share the lifecycle claim_sk. P100 and P200 have successor indicator Y.  

### 1.3 Two-Stage Reversal Processing

**Entry point:** build_gross_reversal_exclusion_ids(full), before CPID and lifecycle.
claim_payment_claimlevel_id. Claim-level/header join uses claim_payment_header_id.  

#### Business-Event Deduplication

Group by internal payment ID, status, payment amount, charge amount, patient  
responsibility, check/EFT date and PCCN. Keep earliest version timestamp  
(NULL last), then lowest header ID and lowest physical claim-level ID.  
Exclude other duplicate physical copies. Internal matching IDs are distinct  
from final R3 CPID and lifecycle claim_sk.  

#### Stage 1: Primary PCCN Matching

- Reversal: claim_status_code = '22'.
- Original candidates: PAYMENT, ZERO_PAY and DENIAL (including status 4),
but not negative-record originals.  
- PCN equal; PCCN non-NULL on both and equal after TRIM.
- Equal absolute charge amounts and absolute payment amounts.
- ABS(reversal payment + original payment) < 0.01.
- Original check/EFT date strictly earlier than reversal check/EFT date.
- Payer-name equality is not required.
- For each reversal choose original by latest payment date, latest version
timestamp, highest physical payment ID, in that order.  
- For multiple reversals selecting one original, lowest physical reversal
ID wins. Losers are not automatically reassigned within Primary.  
- Output: match_method=PAYER_CONTROL_MATCH,
source_stage=PRIMARY_PAYER_CONTROL.  

#### Stage 2: REF*F8 PCCN Matching

- Run immediately after Primary on deduplicated, Primary-unconsumed records.
- Reversal: remaining status 22 with non-NULL normalized REF*F8.
- Original candidate: remaining status != 22, unchanged from existing Pass 2.
- Require same PCN, same normalized provider, and reversal REF*F8 equal to
candidate original PCCN after normalization.  
- Exactly one distinct physical original candidate per reversal.
- Reject an original claimed by multiple Pass 2 reversals.
- No additional amount, charge, chronology or status restriction is applied;
non-22 candidates can include denials or negative records.  
- Output: match_method=REF_F8_PASS2, source_stage=R3_PASS2.

#### Disabled Matching Stages

Same-payer prior-payment, same-day, cross-payer and negative-record matching.  
Unused helper definitions may remain; they are not called. Unmatched non-22  
negative records are no longer removed by negative-record pairing.  

#### Physical Exclusions and Unmatched Reversal Classification

Exclude physical reversal/original pairs matched in either stage, plus  
business-event duplicate copies. Do not exclude an unmatched status-22  
representative solely for status 22. The new nullable Gold column is:  
reversal_exclusion_reason_code STRING  
Only two non-NULL reason codes are permitted:  
REVERSAL_ONLY_RECORD  
REVERSAL_ORIGINAL_NOT_FOUND  
Classify an unmatched status-22 survivor against complete relevant Silver  
physical history, using its OWN PCN + PCCN + provider (not REF*F8 target).  
- No OTHER physical version sharing those values: REVERSAL_ONLY_RECORD.
- At least one OTHER physical version sharing them:
REVERSAL_ORIGINAL_NOT_FOUND.  
All other surviving records have NULL. Matched records are absent from Gold,  
so no reason code is assigned to them. The helper  
add_reversal_exclusion_reason(full, surviving, reversal_result) runs after  
r3_claim_history(). The target schema is evolved with the nullable column.  

#### Reversal Working Tables

- tmp_payment_summary_gross_reversal_results: Primary/REF*F8 pairs and
unmatched ORPHAN_REVERSAL outcomes (internal match_method, not a Gold reason).  
- tmp_payment_summary_gross_reversal_exclusion_ids: physical IDs to exclude.
The working result table is temporary and overwritten; the unmatched reason  
is persisted on surviving Gold rows, not as a separate permanent outcome table.  

#### Reversal Scenarios

1. Primary: C100/P100 original +500 June 1, status-22 reversal -500 June 10,  
matching absolute charges: if all predicates pass, both are excluded.  
2. REF*F8: C200/P100 original and C200/P200 reversal REF*F8=P100, same  
provider and unique candidate: Primary fails on PCCN; Stage 2 matches;  
both are excluded.  
3. Only: C300/P300 status-22 has no eligible match and no other physical  
version with its PCN/PCCN/provider: survives as REVERSAL_ONLY_RECORD.  
4. Original not found: C400/P400 original +300 and reversal -500 have the  
same PCN/PCCN/provider; Primary amount cancellation fails and no REF*F8  
match exists. Both survive; only reversal gets  
REVERSAL_ORIGINAL_NOT_FOUND.  
5. Ambiguous REF*F8: C500/P200 reversal REF*F8=P100 finds two distinct  
available C500/P100 originals. Stage 2 rejects them; if there is no  
other C500/P200 version, reversal gets REVERSAL_ONLY_RECORD.  
6. Competing reversals: two reversals choose one Primary original; the  
lowest physical reversal ID wins. The other attempts Stage 2 and, if  
unmatched, is classified by its own PCCN history.  
**Note:** Primary greedy ranking and REF*F8 uniqueness are preserved business
rules, not proof of an unambiguous true predecessor. Test complex cases.  

### 1.4 Gold Summary and CAS Adjustment Mapping

Entry points: transform_to_gold(joined), GROSS_SUMMARY_SCHEMA, final run_pipeline().  
- a. join_summary_data() joins Silver claim-level and header by
claim_payment_header_id, scoped to the affected provider/PCNs.  
- b. transform_to_gold() maps direct fields from Silver, including:
- patient_control_number, payer_claim_control_number, claim_status_code
- total_payment_amount, total_claim_charge_amount
- payment_date, production_date
- version_timestamp derived from header gs04_date + gs05_time
- payer, payee, patient, subscriber, provider, remark, amount and quantity fields.
- c. The CPID and lifecycle functions populate derived identity/history fields
after the direct mapping (see sections 1 and 2).  
- d. build_gross_summary_adjustments() maps CAS adjustment slots from Silver
claim adjustments using surviving physical claim-level lineage. The existing  
adjustment lookup and total-adjustment aggregation remain in place.  
- e. Five description fields currently use NULL placeholders where the approved
lookup mapping is not supplied; they should not be presented as populated.  
- f. The final parent projection uses .select(*GROSS_SUMMARY_SCHEMA) to preserve
the notebook's configured target column order.  
- g. The nullable reversal_exclusion_reason_code is included in the final Gold
projection and is populated for unmatched status-22 survivors.  
- h. Initial load creates/overwrites the external Delta target; incremental
processing uses replace_impacted_gross_rows() to delete affected PCN history  
and append rebuilt parent/adjustment records.  

### 1.5 `run_pipeline()` Execution Order

1. load_summary_tables(): select Silver claim-level records in PARAM1/PARAM2.  
2. load_full_gross_history_for_impacted_pcns(): reload impacted PCN history.  
3. join_summary_data(): claim-level/header join.  
4. build_gross_reversal_exclusion_ids(): reversal pairs and exclusions.  
5. transform_to_gold(): direct-mapped parent records; remove excluded IDs.  
6. apply_claim_payment_id_key_logic(): MAIN/FALLBACK CPIDs and mapping.  
7. r3_claim_history(): lifecycle claim_sk, REF*F8 reason and successor.  
8. add_reversal_exclusion_reason(): classify unmatched status-22 survivors.  
9. build_gross_summary_adjustments(): adjustment details and totals.  
10. replace_impacted_gross_rows(): write rebuilt Gold history.  

## 2. Claim Lifecycle: Detailed Algorithm

**Function:** r3_claim_history(spark, full, surviving), Cell 2
**Target column:** claim_sk (there is NO separate claim_lifecycle_key column)
**Implementation note:** This describes the code as written, including limitations. The
examples use invented identifiers and dates solely to illustrate behavior.  

### 2.1 Input and Normalization

The function receives:  
full      = all Silver claim-level and header history for impacted PCNs  
surviving = Gold parent rows remaining after matched-pair/duplicate exclusions,  
already enriched with claim_payment_id (CPID MAIN/FALLBACK).  
It joins claim-level to header by claim_payment_header_id, selecting:  
rid = physical claim_payment_claimlevel_id  
pcn = patient_control_number  
provider = header.provider_name  
pccn = payer_claim_control_number  
raw_f8 = other_claim_related_original_reference_number  
status = claim_status_code  
ts = to_timestamp(gs04_date + gs05_time, 'yyyy-MM-dd HHmmss')  
r3_norm() applies UPPER(TRIM()) and removes ALL whitespace using regex \s+.  
npccn = normalized PCCN  
nf8 = normalized REF*F8  
nprovider = normalized provider  
The function drops duplicate physical rid values, then joins the surviving  
physical IDs and their CPIDs to make an 'active' set.  

### 2.2 Predecessor Candidate Resolution

'roots' groups full history by (pcn, nprovider, npccn) and calculates:  
first_ts = MIN(ts)  
A current claim's normalized REF*F8 is compared to roots.npccn, requiring  
same PCN and normalized provider. This uses FULL history, including reversed  
predecessors, not just the surviving Gold rows.  
The code also counts DISTINCT surviving CPIDs per predecessor PCCN:  
cpid_count = COUNT(DISTINCT claim_payment_id)  
If more than one, a reference to that PCCN is AMBIGUOUS.  

### 2.3 REF*F8 Reason Precedence

- 1) nf8 is NULL/empty                  -> NULL
- 2) current status = '22'             -> REVERSAL_ROW
- 3) nf8 matches ^X+$                  -> MASKED
- 4) nf8 = current npccn               -> SELF_REFERENCE
- 5) no same-PCN predecessor, but PCCN
found under another PCN/provider  -> OTHER_PATIENT  
(the code checks the same provider for this cross-PCN lookup)  
- 6) no same-PCN predecessor           -> NOT_FOUND
- 7) predecessor first_ts >= current ts-> LATER_PCCN
- 8) predecessor cpid_count > 1        -> AMBIGUOUS
- 9) otherwise                         -> MATCHED
Only reason='MATCHED' creates a graph edge:  
(pcn, nprovider, src=current npccn, dst=referenced nf8)  

### 2.4 Graph Root Resolution

The graph nodes are DISTINCT (pcn, nprovider, npccn) in full history.  
Each node starts with root=npccn and root_ts=first_ts.  
The code makes edges bidirectional and repeatedly sends each node's current  
(root, root_ts) label to neighboring nodes. At every iteration it selects the  
label with earliest root_ts (ties by alphabetical root PCCN).  
It stops when no node's root changes, or raises an error after 100 iterations.  
Thus every PCCN in a connected MATCHED component gets the earliest-timestamp  
PCCN as root. The code does not explicitly follow arrows to the oldest  
predecessor; it chooses the earliest timestamp in the connected component.  

### 2.5 Lifecycle `claim_sk` Derivation

The notebook computes:  
root_cpid_count = COUNT(DISTINCT claim_payment_id)  
grouped by active (pcn, nprovider, npccn)  
extra = CASE WHEN root = npccn AND root_cpid_count > 1  
THEN claim_payment_id ELSE NULL END  
key_parts = concat_ws('|', pcn, nprovider, root, extra)  
r3_lifecycle_claim_sk = sha2(key_parts, 256)  
The function joins this output back to surviving rows, DROPS the previous  
claim_sk and renames r3_lifecycle_claim_sk to claim_sk.  
Note: concat_ws skips NULL inputs. The optional CPID is appended only for  
rows where root=current PCCN and the count of surviving CPIDs at the ROOT PCCN  
is >1. This is a precise code condition, not a guarantee that all connected  
claims with multiple root CPIDs share one lifecycle key.  

### 2.6 Three-Claim Correction Chain

Assume all three have PCN='C100', provider='CARLINVILLE', distinct CPIDs,  
and none is excluded by reversal/duplicate logic:  
Physical ID  PCCN  REF*F8  GS timestamp         CPID  
CL1          P100  NULL    2026-06-01 10:00     CPID_A  
CL2          P200  P100    2026-06-10 10:00     CPID_B  
CL3          P300  P200    2026-06-20 10:00     CPID_C  
Link classification:  
CL1: NULL (no REF*F8)  
CL2: MATCHED (P100 exists, earlier, unambiguous)  
CL3: MATCHED (P200 exists, earlier, unambiguous)  
Graph:  
P200 -- P100  
P300 -- P200  
Root for P100, P200, P300 = P100 (earliest timestamp).  
Since only one retained CPID exists at root PCCN P100:  
root_cpid_count=1; extra=NULL for all rows.  
key_parts='C100|CARLINVILLE|P100'  
claim_sk=SHA256('C100|CARLINVILLE|P100') for CL1, CL2, CL3.  
The 64-character hexadecimal hash is the actual stored representation;  
'CPID_A' etc. are illustrative labels, not literal SHA256 outputs.  

### 2.7 Independent CPIDs at a Root PCCN

Assume two surviving rows with PCN C200, provider CARLINVILLE,  
PCCN P100, no REF*F8, and different CPIDs (e.g. different service dates):  
CL4: CPID_X  
CL5: CPID_Y  
Root=P100 for both; root_cpid_count=2.  
Because root=npccn, the code appends CPID:  
CL4 key_parts='C200|CARLINVILLE|P100|CPID_X'  
CL5 key_parts='C200|CARLINVILLE|P100|CPID_Y'  
They receive DIFFERENT claim_sk values.  

### 2.8 Multi-CPID Edge Cases

If a correction P200 links to P100, but P100 has two retained CPIDs,  
the P200 link is classified AMBIGUOUS, so it does not join the graph.  
For a connected chain whose root PCCN has multiple CPIDs for another reason,  
the optional CPID is appended only on rows whose npccn equals the root;  
non-root rows can therefore hash different key_parts. This needs a targeted  
regression test before treating all complex multi-CPID chains as validated.  

### 2.9 Successor Indicator

The code takes MATCHED edges and marks the referenced predecessor PCCN with  
has_successor_ind='Y'. After the final join this is renamed to  
ref_f8_successor_ind. In the example, CL1 and CL2 receive 'Y'; CL3 is NULL.  
Only surviving physical rows are written to Gold, although full Silver  
history can establish predecessor links.  

### 2.10 Incremental Lifecycle Refresh

When new Silver claim-level rows fall within (PARAM1, PARAM2], the notebook  
reloads full history for each impacted PCN and reruns CPID and lifecycle logic.  
A newly arriving valid correction can update an older row's claim_sk and  
ref_f8_successor_ind. Existing impacted-PCN Gold history is replaced.  

## 3. REF*F8 Correction-Link Reason Codes

Context: REF*F8 on a current claim points to an earlier payer claim control number (PCCN).  
The notebook compares PCN, normalized provider, normalized REF*F8 and PCCN. It uses  
source GS date/time for predecessor chronology in this implementation. The reason  
is assigned from the complete impacted-PCN Silver history before reversal exclusions.  

### `MATCHED`

Meaning: A valid earlier PCCN exists for the same PCN and normalized provider,  
and the reference is not ambiguous.  
Example: PCN C100, provider CARLINVILLE: claim P200 (GS time June 10) has  
REF*F8=P100; P100 exists with GS time June 1 and one retained CPID. P200=MATCHED.  
Effect: P200 links to P100 in the lifecycle graph; P100 is a predecessor.  

### `NOT_FOUND`

Meaning: REF*F8 is populated, but no matching PCCN is found for the same PCN  
and normalized provider, and no cross-patient match is found under that provider.  
Example: C100/P200 has REF*F8=P999; no P999 exists in the searched history.  
Effect: No correction edge is created.  

### `OTHER_PATIENT`

Meaning: The referenced PCCN is found under the same normalized provider but  
for a different PCN, with no same-PCN predecessor match.  
Example: C100/P200 has REF*F8=P777; P777 exists only under PCN C900 at CARLINVILLE.  
Effect: Do not link claims across patients/PCNs.  

### `SELF_REFERENCE`

Meaning: Current normalized REF*F8 equals the current normalized PCCN.  
Example: C100/P200 has REF*F8=P200.  
Effect: No predecessor edge is created.  

### `LATER_PCCN`

Meaning: A matching predecessor PCCN exists but its earliest GS timestamp is  
not earlier than the current claim's GS timestamp (equal time also qualifies).  
Example: C100/P200 dated June 5 references P100, first seen June 8.  
Effect: No correction edge is created.  

### `AMBIGUOUS`

Meaning: A referenced PCCN has more than one distinct retained claim_payment_id  
for the same PCN and provider, so the notebook cannot choose a unique instance.  
Example: C100/P200 references P100; retained P100 versions have CPID-A and CPID-B.  
Effect: No correction edge is created.  

### `MASKED`

Meaning: Normalized REF*F8 contains only one or more X characters.  
Example: C100/P200 has REF*F8='XXXX'.  
Effect: No correction edge is created.  

### `REVERSAL_ROW`

Meaning: The current row is status 22 and has a populated REF*F8; the reference  
is not used as a correction link. The notebook checks missing REF*F8 first.  
Example: C100/P200 status 22 has REF*F8=P100. Reason=REVERSAL_ROW.  
Effect: Not a correction edge. Reversal pairing is a separate process.  

### `NULL`

Meaning: REF*F8 is absent or normalizes to an empty string.  
Example: C100/P100 has REF*F8=NULL (or only whitespace).  
Effect: No correction edge. This can be an original/unlinked claim.  

### Reason Evaluation Order

The implemented order is: empty reference -> NULL; status 22 -> REVERSAL_ROW;  
masked -> MASKED; self-reference -> SELF_REFERENCE; other patient -> OTHER_PATIENT;  
missing predecessor -> NOT_FOUND; later/equal timestamp -> LATER_PCCN;  
multiple retained predecessor CPIDs -> AMBIGUOUS; otherwise MATCHED.  
This precedence matters: a status-22 row with REF*F8='XXXX' receives  
REVERSAL_ROW, not MASKED. The notebook's chronology uses GS date/time, not a  
complete multi-field production/check-date ordering.  

## 4. Incremental Processing

Window: Silver claim-level rows with rec_insert_datetime > PARAM1 and  
rec_insert_datetime <= PARAM2 trigger the run. PARAM1 can come from the runtime  
parameter or a successful audit row; without either, the older notebook had a  
hardcoded fallback date.   
For every newly impacted PCN, the notebook reloads all provider-scoped Silver  
claim-level history for that PCN, plus matching headers and claim adjustments.  
It does not limit the historical rebuild to the new claim-level rows alone.  

### 4.1 MAIN/FALLBACK Classification

MAIN = SHA256(PCN|normalized PCCN|normalized provider|service-date component).  
Service-date component = earliest service_period_start, otherwise earliest  
service_date, from the physical version's own Silver service lines.  
FALLBACK = SHA256(PCN|normalized PCCN|normalized provider|billed amount).  
The claim-wide type is FALLBACK if any surviving version has no date component,  
or the documented service-period-only billed-amount check fails.  
Example: Wave 1 has C100/P100, billed 100.00, service date June 1 -> MAIN.  
Wave 2 adds another C100/P100 version with no service dates. Rebuilding C100  
switches both surviving versions to FALLBACK. claim_instance_key_type=fallback.  
The two versions may have different CPIDs if their billed amounts differ.  

### 4.2 Sticky FALLBACK

Once a claim (same PCN, normalized PCCN and provider) was stored as FALLBACK,  
it must remain FALLBACK even if a later load has complete dates.  
Example: Wave 1 C200/P200 has no service date -> FALLBACK. Wave 2 adds a  
fully dated C200/P200 version. The existing Gold FALLBACK state is read before  
replacement; both remain FALLBACK. Old-to-new CPID mapping captures changed IDs.  

### 4.3 REF*F8 Relationship Refresh

The notebook re-evaluates predecessor links from complete impacted-PCN history.  
Example: Wave 1 C300/P300 has REF*F8=P200, but P200 is absent -> NOT_FOUND.  
Wave 2 brings C300/P200 with an earlier GS timestamp. Rebuilding C300 can  
change P300's reason to MATCHED. No link is made if the predecessor is later,  
self-referenced, cross-patient or ambiguous.  

### 4.4 Lifecycle Key Refresh

claim_sk now represents the correction lifecycle, not the old PCN/payee hash.  
The notebook hashes PCN, normalized provider and the resolved root PCCN; it  
conditionally adds CPID to distinguish independent unlinked root instances.  
Example: Wave 1 C400/P100 is an unlinked root. Wave 2 C400/P200 references  
P100 and qualifies as MATCHED. Both receive the same lifecycle claim_sk.  
Separate independent unlinked CPIDs can receive different lifecycle keys.  

### 4.5 Successor Indicator Refresh

A retained predecessor PCCN gets 'Y' if a valid MATCHED successor references it.  
Otherwise the field is NULL. The link graph is built from full history, so  
reversed predecessor/successor versions may still influence relationships.  
Example: Wave 1 C500/P100 has no successor -> NULL. Wave 2 C500/P200 has  
REF*F8=P100 and is a valid correction -> P100 becomes 'Y'; P200 remains NULL  
unless another valid correction references P200. Every retained version of the  
referenced predecessor PCCN is marked 'Y'.  

### 4.6 Reversal Reprocessing

On each impacted-PCN rebuild, only Primary PCCN matching and then REF*F8  
matching execute. Matched reversal/original pairs and duplicate physical  
copies are excluded. Unmatched status-22 representatives survive and are  
classified as REVERSAL_ONLY_RECORD or REVERSAL_ORIGINAL_NOT_FOUND using  
complete Silver history. Unmatched non-22 negative records are not excluded  
by the removed negative matching stage.  
Example: Wave 1 C600/P100 payment +60.00. Wave 2 adds a status-22 reversal  
-60.00 with eligible PCCN and original earlier check date. If all Primary  
predicates pass, both disappear. If no Primary or unique REF*F8 pair exists,  
the reversal remains flagged. If an original arrives later and qualifies,  
reprocessing the impacted PCN removes the newly matched pair.  
The revised incremental replacement uses the impacted Silver PCN scope even  
when zero parent records survive, removing stale Gold parent/child history.  

### 4.7 Incremental Validation Checklist

- Capture Gold Delta version after Wave 1; record the exact PARAM1/PARAM2 window.
- Insert Wave 2 synthetic Silver records with the same test marker and fresh
rec_insert_datetime values; ensure the new window includes them.  
- Run the Gross workflow, then capture the new Gold Delta version.
- Compare both versions for claim_payment_id, claim_instance_key_type,
service_date_component, claim_sk, ref_f8_link_reason_code,  
ref_f8_successor_ind, reversal_exclusion_reason_code and physical ID inclusion/exclusion.  
- Check old-to-new CPID mapping when IDs change.
- Confirm no unrelated PCNs changed and no duplicate physical Gold IDs exist.
- For tests dependent on absent history, use NOT_RUN rather than a false PASS.

## 5. Bidirectional Graph Propagation and Directionality

The notebook represents the correction graph as PySpark DataFrames: nodes,  
MATCHED REF*F8 edges, and labels (root PCCN, root timestamp). It does not use  
GraphFrames, GraphX or NetworkX.  
The current edges point from corrected claim to predecessor:  
P200 -> P100; P300 -> P200.  
The algorithm sends a node's current root label from source to destination.  
If only these original edges were retained, P100's earliest root could not  
travel forward to P200 and P300. The code therefore adds reverse edges:  
P100 -> P200; P200 -> P300.  
For P100 (June 1), P200 (June 10), P300 (June 20):  
Initial: P100=P100, P200=P200, P300=P300.  
Iteration 1: P100=P100, P200=P100, P300=P200.  
Iteration 2: P100=P100, P200=P100, P300=P100.  
The earliest root timestamp wins; ties are resolved by root PCCN. The process  
stops at convergence, with a maximum of 100 iterations.  
Alternative asked in the walkthrough: reverse the original edge direction to  
predecessor -> successor (P100 -> P200 -> P300), and remove the reverse-edge  
union. For a valid chronological chain, this can propagate P100 forward and  
produce the same result. It is not generally equivalent to the current  
undirected connected-component algorithm, so branching, ambiguous and complex  
multi-CPID cases require regression testing before changing the code.  
Bidirectional edges affect only lifecycle-root propagation. They do not  
reverse REF*F8 business links, change successor flags or alter reversal pairs.  
No such code change has been made.  
