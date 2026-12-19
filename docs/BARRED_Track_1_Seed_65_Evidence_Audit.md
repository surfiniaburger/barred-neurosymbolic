# BARRED Track 1 — Seed 65 Evidence Audit

## Question audited

**Claim:** "The code is vulnerable to a use-after-free of a `net_device` in `ri_tasklet` because it stores a pointer returned by `dev_get_by_index_rcu()` in `skb->dev` and then releases the RCU read-lock before the pointer is used."

**Result:** **Structural unprotected access confirmed for this exact claim; runtime UAF trigger unverified.** In `ri_tasklet`, `rcu_read_lock()` is taken, `skb->dev = dev_get_by_index_rcu(&init_net, skb->skb_iif)` is assigned, and `rcu_read_unlock()` is called immediately after (in both the NULL and non-NULL branches). The code then uses `skb->dev` (`dev_queue_xmit(skb)` in the egress path, `skb->dev->hard_header_len` in the ingress path) **after** the RCU read lock has been released. `dev_get_by_index_rcu` returns a pointer protected by the RCU read lock; dereferencing it after `rcu_read_unlock()` is an unprotected access that can become a use-after-free if concurrent device removal frees the `net_device` before the dereference (though the device may still be allocated if no removal occurs, and no execution trace or interleaving is demonstrated here). The benchmark `vulnerable` label aligns with this defect pattern.

## What was examined

1. Seed 65 is from the 50-seed manifest (oracle `vulnerable`), `triage_likely_valid` group.
2. The relevant code:
   ```c
   rcu_read_lock();
   skb->dev = dev_get_by_index_rcu(&init_net, skb->skb_iif);
   if (!skb->dev) {
       rcu_read_unlock();
       dev_kfree_skb(skb);
       ...
       break;
   }
   rcu_read_unlock();
   skb->skb_iif = _dev->ifindex;
   if (from & AT_EGRESS) {
       dev_queue_xmit(skb);
   } else if (from & AT_INGRESS) {
       skb_pull(skb, skb->dev->hard_header_len);
       netif_receive_skb(skb);
   }
   ```
   `rcu_read_unlock()` precedes all uses of `skb->dev`.
3. `dev_get_by_index_rcu` returns a pointer protected by the RCU read lock; dereferencing it after releasing the RCU read lock is an unprotected access that can become a use-after-free if device removal frees the device before the dereference (it is not unconditionally a use-after-free if the device remains allocated).

## Evidence ledger

| Required question | Evidence | Conclusion |
|---|---|---|
| What is the alleged bad operation? | Use of `skb->dev` after `rcu_read_unlock()`. | Identified precisely. |
| Is `rcu_read_unlock` called before use? | Yes — in both branches. | Lock released early. |
| Is `skb->dev` used after unlock? | Yes — `dev_queue_xmit`, `skb->dev->hard_header_len`, `netif_receive_skb`. | Unprotected post-unlock access (UAF if freed). |
| Is a trigger demonstrated? | No — no execution evidence or supported interleaving demonstrating a concurrent device-removal race is included in this audit. | Trigger unverified. |

## Why the model results

The GEPA predicate identifies a real structural defect: `rcu_read_unlock()` is called before `skb->dev` is dereferenced, leaving an unprotected access that can become a use-after-free if device removal frees the `net_device` before use. However, no execution evidence or interleaving is provided to demonstrate the race trigger. The benchmark `vulnerable` label aligns with this defect pattern.

Verdict: **Unprotected post-RCU-unlock access confirmed; runtime UAF trigger unverified** (benchmark label agrees with the structural defect).

## Audit boundary

Limited to the exact seed-65 claim. Does not prove all of ifb safe, does not assess other paths, and does not depend on the CVEFixes `vulnerable` label (which agrees here).
