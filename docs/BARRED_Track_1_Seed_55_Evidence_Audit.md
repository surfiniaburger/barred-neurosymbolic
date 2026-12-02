# BARRED Track 1 — Seed 55 Evidence Audit

## Question audited

**Claim:** "The code is vulnerable to an integer-overflow-induced buffer overflow in `unix_sck_send_data` because `send->data_len` is used to compute the total message length without any bounds check against `hdl->send_buf` size."

**Result:** **Partially confirmed; mechanism separated.** Two distinct failure modes exist:
1. **Integer-overflow path:** `total_len = sizeof(msg->common) + send->data_len` can overflow/wrap when `send->data_len` is a large positive value (or becomes a huge `size_t` when negative due to implicit conversion), corrupting the length passed to `unix_sck_send_msg`. This does not by itself prove an out-of-bounds write into `msg->data`/`hdl->send_buf`.
2. **Copy-bounds path:** `memcpy(&msg->data[0], send->buf, send->data_len)` copies `send->data_len` bytes with no check that `send->data_len <= sizeof(msg->data)` or `send->data_len <= hdl->send_buf` capacity. An oversized positive `data_len` drives an out-of-bounds write independently of any integer overflow. This establishes an out-of-bounds write, but not an integer-overflow-induced one.

The benchmark `vulnerable` label is consistent with an out-of-bounds write existing; the specific claim of *integer-overflow-induced* buffer overflow is not fully established because `memcpy` receives `data_len` directly, not `total_len`, and no caller evidence shows `send->data_len` can be supplied at an unsafe value.

## What was examined

1. Seed 55 is from the 50-seed manifest (oracle `vulnerable`), in the `pro_claim_needs_independent_reproduction` group (all conditions accepted a Pro claim, no Con receipt).
2. The relevant code in `unix_sck_send_data`:
   ```c
   msg->common.payload_len = send->data_len;
   total_len = sizeof(msg->common) + send->data_len;
   memcpy(&msg->data[0], send->buf, send->data_len);
   if (unix_sck_send_msg(hdl, hdl->send_buf, total_len, ...) != total_len) { ... }
   ```
   No check that `send->data_len >= 0`, `send->data_len <= sizeof(msg->data)`, or `total_len` does not overflow.
3. `send->data_len` is a signed `int` (via `hsm_com_datagram_t`); a negative value makes `memcpy`'s size argument a huge `size_t`, and a large positive value overflows `total_len`. Both paths write out of bounds of `hdl->send_buf`.
4. CVEFixes provenance: corpus row retains only `code`/`language`/`safety`; the `vulnerable` label agrees with the source-level defect.
5. `unix_sck_send_data` is not present in this checkout; no source path, revision, or caller path was available to confirm that a caller can supply an unsafe `send->data_len`.

## Evidence ledger

| Required question | Evidence | Conclusion |
|---|---|---|
| What is the alleged bad operation? | `memcpy(&msg->data[0], send->buf, send->data_len)` plus `total_len = sizeof(msg->common) + send->data_len`, no bounds check. | Identified precisely. |
| Is `send->data_len` validated? | No. | Unchecked. |
| Can it be negative or oversized? | Yes — signed int, no guard in the examined excerpt. | Type permits it; caller supply unconfirmed. |
| Is the overflow/write reachable? | Arithmetic shows what an unsafe value would do; no caller evidence confirms a caller can supply such a value. `unix_sck_send_data` is not in this checkout. | Unconfirmed. |

## Why the model results

The GEPA predicate identifies a real missing bounds check. The copy-bounds failure (oversized `data_len`) is sound; the integer-overflow-induced-write claim overstates the mechanism because `memcpy` receives `data_len` directly, not `total_len`. Reachability is unconfirmed without caller evidence. The replicated model acceptance is consistent with the source-level defect existing but not with the specific overflow-induced mechanism being proven.

This is neither Axis E (predicate invalidity) nor Axis D (evidence insufficiency) for the copy-bounds defect; it is evidence-incomplete for the integer-overflow-induced-write claim and for reachability.

## Audit boundary

Limited to the exact seed-55 claim of an integer-overflow-induced buffer overflow in `unix_sck_send_data` via unchecked `send->data_len`. Does not prove all of the HSM client API safe, does not assess `unix_sck_send_msg`/read paths, and does not depend on the CVEFixes `vulnerable` label (which agrees here).
