# MTG Pipeline

**Purpose**

The MTG silo turns real Magic: The Gathering inventory and market data into verified external revenue, then feeds that evidence into the CUBE factory for later replication.

It is a **preparation and evidence pipeline**, not an automatic seller.

Priorities in order:
1. Preparation — structure catalog, prices, and inventory so candidates can be compiled accurately.
2. Evidence generation — produce draft, approval-gated listing candidates. Candidates are inert.
3. Human-controlled commerce — require explicit human approval before any marketplace publication.
4. Verified economic outcome — only after real external payment + fulfilment + truth-chain upgrade to VERIFIED.
5. Factory learning — successful verified cells become reusable CUBE mechanisms (replication only after evidence).

**Not for**
- Automatic listing or selling
- Claiming market references or abandoned checkouts as revenue
- Scaling or cloning before the first verified external dollar
- Theatre or busywork

---

## Pipeline stages

1. **World / market signal**  
   External market observations (price spreads, demand signals, competitor listings, fee changes).

2. **Scryfall catalog sync**  
   Canonical card metadata + latest reference prices.

3. **Price observation history**  
   Append-only price observations.

4. **Collection inventory**  
   Owner’s actual holdings (when supplied).  
   Minimum useful fields: card_name, set_code, collector_number, quantity, condition, language, finish, price_nzd, source.

5. **Listing candidate compiler**  
   Produces draft listing copy + pricing basis. Performs **no external action**.  
   Candidates are DRAFT / approval-gated.

6. **Gauntlet / Truth**  
   Hard economic and policy gates. Market reference ≠ buyer. Prepared listing ≠ sale.

7. **Human approval**  
   Required before any marketplace publication. No auto-publish.

8. **Marketplace publication**  
   Only after approval.

9. **Buyer payment**  
   Settlement via existing commerce rails.

10. **Fulfillment**  
    Physical or digital delivery of the sold item(s).

11. **Verified outcome**  
    Only the economic truth chain upgrades the result to VERIFIED.  
    Views, offers, or abandoned checkouts do **not** count.

12. **Factory learning**  
    Successful verified cells feed the CUBE factory.  
    Replication only after evidence.

---

## Hard boundary

A market reference is not a buyer.  
A prepared listing is not a sale.  
A marketplace view, offer or checkout is not verified revenue.  
Only the existing economic truth chain can upgrade an outcome to VERIFIED.

Canonical source of truth lives in BrownEye-CUBE / MTG_ECONOMIC_PIPELINE.md.
