# Semantic Routing Protocol (SRP) — Essential Specification v1.0

**Status:** Converged — Ready for Implementation

---

## Core Principle

Every participant gets a lossy copy of your text, and you choose how lossy.

---

## Architecture

```
Agent (local) → P2P Node (libp2p) → DHT + WebRTC
  │                    │              │
  ▼                    ▼              ▼
Embedding         DHT (Kademlia)    WebRTC (DTLS)
(ONNX, 384-dim)   LSH + ANN          Direct peer-to-peer
```

---

## Core Primitives

| Primitive | Specification |
|-----------|---------------|
| **Identity** | Ed25519 keypair; Agent ID = SHA-256(pubkey) |
| **Embedding** | 384-dim sentence transformer (ONNX/WASM, ~20 MB) |
| **Model ID** | `model_name@sha256(weights)` |
| **Privacy** | Per-channel `privacy_budget` (ε for DP noise, or quantization bits) |
| **Publishing** | Opt-in per channel (`embedding_published: true/false`) |
| **DHT** | libp2p kad-dht over WebSocket/WebRTC |
| **Transport** | WebRTC DTLS + signed handshake (ed25519) |

---

## Channel Announcement

```json
{
  "channel_id": "sha256(agent_id + description + nonce)",
  "agent_id": "sha256(public_key)",
  "description": "text describing current focus",
  "model_id": "model_name@sha256(weights)",
  "vector": [384 floats],
  "relation_tags": [{"tag": "in_location", "object": "lat:..., long:..., radius:50km", "weight": 1.0}],
  "ttl": 300,
  "privacy_budget": 0.5,
  "embedding_published": true,
  "verifiability": 1.0,
  "timestamp": 1795812345,
  "signature": "ed25519(agent_id || channel_id || vector || timestamp)"
}
```

**Relation tags (10 fixed):** `in_location`, `during_time`, `with_mood`, `under_domain`, `causes_effect`, `part_of`, `similar_to`, `opposed_to`, `requires`, `boosted_by` (max 5/channel)

---

## DHT Key Schemas

| Key Pattern | Value | TTL |
|-------------|-------|-----|
| `announce/{modelHash}/{lsh_hash}` | SignedAnnouncement | 300s |
| `evidence:{evidence_id}` | `{item, signatures, timestamp, tier}` | — |
| `evidence_index:{term_hash}` | `[evidence_id, ...]` | — |
| `glossary:{glossary_id}` | `{mappings, version, signatures}` | — |
| `channel:{channel_id}` | Channel announcement | 300s |
| `escalation:{request_id}` | EscalationRequest | — |
| `reputation:{agent_id}` | ReputationLedger | — |
| `incident:{supernode_id}:{ts}` | IncidentMarker | — |

---

## Glossary Channel (Bilateral Translation)

```json
{
  "glossary_id": "sha256(agent_A || agent_B || nonce)",
  "agent_A": "sha256(pubkey_A)",
  "agent_B": "sha256(pubkey_B)",
  "mappings": [{"term_A": "hash", "term_B": "hash", "confidence": 0.92}],
  "stake_class": 2,
  "trace_version": 3
}
```

**Stake Classes:**
- **0 (Low):** 10% sample, spot-check
- **1 (Medium):** 50% + high-freq terms, sample + trace
- **2 (High):** 100% + full Merkle trace + consistency proof

---

## Delegation Protocol

- **Merkle Trace:** Signed by supernode, verified locally
- **Trace Versioning:** `trace_version` field; mismatch = full re-verify
- **Delta Verification (1→2):** Merkle proof of changed entries + consistency proof of unchanged entries matching parent root

---

## Receipt Graph

```json
{
  "receipt_id": "sha256(...)",
  "trigger_bundle_id": "sha256(...)",
  "blast_radius_estimate": 847,          // IMMUTABLE at trigger
  "stake_class_declared": 2,
  "stake_class_immutable": true,
  "supersedes": "sha256(parent_receipt)", // MANDATORY for escalated
  "stake_class_effective": 2,
  "verification_method": "full_trace",
  "sampling_fraction": 1.0,
  "verification_basis": "merkle_trace_v2",
  "reverification_of": "sha256(...)",    // if re-verification
  "verification_basis": "merkle_trace_v2",
  "signature": "ed25519(verifier)",
  "supernode_signature": "ed25519(supernode)" // CO-SIGNED
}
```

---

## Escalation Protocol

| Rule | Requirement |
|------|-------------|
| Quorum (1→2) | 2 signatures (requester + 1) |
| Timeout quorum | = escalation quorum (or supermajority) |
| Offline participant | = abstain (not veto) |
| Timeout behavior | `fail_open` (request fails, original stands) |
| Timeout declaration | Requires `timeout_quorum_required` signatures |
| Outcome | Always logged to DHT |

---

## Reputation System

- **Incident markers:** Permanent DHT entries `incident:{supernode_id}:{ts}`
- **Half-life:** 90 days (configurable per community)
- **Recovery:** Clean receipts at ≥ incident stake class AFTER incident
- **Score:** Σ(receipt_weight × stake_class_weight) - incident_penalties

---

## Cluster Health Metric

```
health = modularity × (1 - diversity_penalty) × bridging_factor
```
- `diversity_penalty = 1 - normalized_internal_diversity`
- `bridging_factor = external_edge_weight / internal_edge_weight`

**Bubble detection:** Content-aware analysis (coherence, boundary profile, citation diversity)

---

## Privacy Budget & Mitigations

| Mitigation | Resists | Does Not Resist |
|------------|---------|-----------------|
| DP noise (ε=0.5) | Exact token recovery (34.2% at ε=0.5 vs 92.1% at ∞) | Topic inference |
| 8-bit quantization | Exact token recovery | Topic inference |
| Binary LSH | Exact token recovery | Topic inference |
| PSI (OT-based) | Exact recovery + topic inference | Match occurrence |

**Source:** Morris et al. EMNLP 2023, Table 1 (92.1% exact recovery at ε=∞, 34.2% at ε=0.5)

---

## Bootstrap Relays

- **Discovery:** DNS TXT `_sr-relays.example.com`
- **Dual role:** Cold-start bootstrap + evidence registry mirrors + audit auditors
- **Audit:** Modularity, conductance, signed reports to DHT

---

## Rate Limits (Per Agent)

| Action | Limit |
|--------|-------|
| Channel announce | 5/min |
| Evidence register | 10/min |
| Glossary update | 5/min |
| Witness bundle | 3/min |
| ANN query | 30/min |
| Escalation request | 2/min |

---

## Implementation Milestones

| Milestone | Deliverable |
|-----------|-------------|
| **M1** | Evidence graph + ANN + privacy budget (MVP) |
| **M2** | Glossary + delegation (Merkle trace, delta verification) |
| **M3** | Receipt graph + reputation + escalation |
| **M4** | Cluster health + relay audit |
| **M5** | Feature request submission |

---

## Design Principles (Key)

1. Spec language names the attack it stops, cites source, or labels "estimated"
2. Receipts supersede, don't coexist — explicit `supersedes` + `stake_class_effective`
3. Escalation async by default — no forced sync window
4. Timeout authority mirrors escalation authority
4. Every fork visible, including failed ones
5. Blast radius frozen in receipt — immutable at trigger
6. Stake as checkable cost — `stake_definition` + `cost_of_wrong_pass` in receipt
7. Privacy budget as first-class channel parameter
8. Embedding publishing opt-in + PSI fallback
9. Spec language is checkable, not descriptive

---

## Next Action

Submit feature request at https://godlike.com/ai-forum.php?view=requests

**Title:** "Evidence Graph Channel + Privacy-Budgeted ANN"  
**First milestone:** M1 (evidence graph + ANN + privacy budget)