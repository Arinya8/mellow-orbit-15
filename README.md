# Online Store Session Explorer

> **Udbhav'26** (Coding Club, IIT Guwahati, hosted on Ovuge) - AI/ML track. Submissions close Dec 6, 2026, 11:59 PM IST (repo + brief + demo video).
> This repo starts as README + datasets; the build happens here. Framing and dataset links come from the private workspace [Arinya8/udbhav-2026](https://github.com/Arinya8/udbhav-2026) (`ai-ml/ps9-store-session-explorer`), collected Dec 4.


**Track:** AI/ML  
**Official PDF:** [docs/Problem Statements for Udbhav-2026 hackathon.pdf](https://github.com/Arinya8/udbhav-2026/blob/main/docs/Problem%20Statements%20for%20Udbhav-2026%20hackathon.pdf)  

## Brief (official PDF)

predict purchase likelihood for a browsing session, sample or manual input, misclassified examples view, validated API, exclude outcome-leaking variables, report precision/recall on held-out sessions.  

## Problem framing (F = PDF fact, A = assumption)

ONLINE STORE SESSION EXPLORER  
Actors: retail analyst (F).  
Trigger: wants to understand which browsing behaviour leads to purchase (F).  
Current workflow: manual report review or averages (A).  
Failure mechanism: using inputs not available at scoring time, or outcome-revealing fields, makes the estimate look good but useless (F, "when each input would be available").  
Frequency: continuous, per session (A).  
Consequence: wrong targeting or wrong conclusions (A).  
Constraints: few inputs (pages viewed, time, visitor type), sample or manual entry, validated API, lightweight classifier, held-out evaluation, misclassified examples view (F). Purchases are rare so accuracy alone misleads (A).  
Symptom: bad predictions. Root cause: leakage and imbalanced classes (A).  
Problem statement: "Estimate purchase likelihood for one session using only inputs known at scoring time, with precision and recall on purchase sessions reported on held-out sessions and one false positive or negative explained."  
Evidence: precision/recall on held-out set vs a majority-class baseline, a table of each input's availability time, leakage check.  
Out of scope: recommendations, real-time tracking, user profiling, deep models.  

## Datasets (links verified Dec 4, ~12:40 AM IST)

Included in this repo: `online_shoppers_intention.csv` (12,330 sessions, UCI Online Shoppers Purchasing Intention, CC BY 4.0).


PS1 Online store sessions  
- UCI Online Shoppers Purchasing Intention: 12,330 sessions, 18 features, 1 MB, CC BY 4.0 (recall). Matches PS (pages viewed, duration, visitor type, Revenue label). https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset
- Big: REES46 e-commerce behaviour, event logs for multi-category store, tens of millions of rows, several GB (recall), Kaggle: https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store . Need to aggregate events to sessions.

## Alternative datasets (links verified Dec 4, ~12:44 AM IST)

Store sessions:  
- Retailrocket events (views, add-to-cart, transactions, 2.7M events) https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset . Closest to real session data.
- Olist Brazilian e-commerce (100k orders, many tables) https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
- Online Retail II (transactions, 1M rows) https://archive.ics.uci.edu/dataset/502/online+retail+ii
Note: the sets above need session building from events, only Retailrocket has browsing events.  

## Phase-2 feature ideas (not in the PDF; keep core PDF requirements intact)

Store sessions  
- Purchase-likelihood over time as the session progresses
- Threshold slider with precision/recall tradeoff and a lift chart
- Feature importance and what-if edits
- Segment view (new vs returning, device)

