# Multi-Way Graph Game Swap Engine (Design Specification)

- **Author:** Role 1 (Integration, Security & Hardware Lead)
- **Target Sprint:** Post-Wednesday R&D (`PG-105`)
- **Pre-Provisioned Models:** `swap_listings`, `swap_cycles` (`backend/app/models/advanced.py`)

---

## 1. Motivation
Peer-to-peer game disc bartering fails when two players lack mutual wants (double coincidence of wants failure). Modeling active listings as a directed graph unlocks **3-way and 4-way atomic disc exchanges**:

$$A \xrightarrow{\text{wants}} B \xrightarrow{\text{wants}} C \xrightarrow{\text{wants}} A$$

## 2. Graph Formulation & Bounded DFS
- **Vertices ($V$):** `OPEN` `SwapListing` records.
- **Edges ($E$):** $(v_i \to v_j) \in E$ iff $v_i.\text{owner\_id} \neq v_j.\text{owner\_id}$ and $v_i.\text{desired\_title} = v_j.\text{offered\_title}$.
- **Bounded Elementary Cycle Discovery:** Depth-limited DFS ($2 \le k \le 4$) with canonical start-vertex ordering ($v_{\text{start}} = \min(C)$) to avoid rotational duplicates.
- **Complexity:** $O(n \cdot \Delta_{\text{out}}^{K_{\max}-1})$ time and $O(n + |E|)$ space.

## 3. Distributed Confirmation State Machine

```mermaid
stateDiagram-v2
    [*] --> OPEN: Player lists disc
    OPEN --> CYCLE_PROPOSED: Engine detects cycle (k = 2..4)
    CYCLE_PROPOSED --> PARTIALLY_ACCEPTED: First player confirms (24h TTL)
    PARTIALLY_ACCEPTED --> LOCKED_FOR_COURIER: All k players confirmed
    CYCLE_PROPOSED --> ROLLED_BACK: Timeout or decline
    PARTIALLY_ACCEPTED --> ROLLED_BACK: Timeout or decline
    LOCKED_FOR_COURIER --> COMPLETED: Courier verifies & delivers
    ROLLED_BACK --> OPEN: Remaining listings return to pool
```
