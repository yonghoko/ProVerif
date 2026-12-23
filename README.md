                  _oo0oo_
                 o8888888o
                 88" . "88
                 (| -_- |)
                 0\  =  /0
               ___/`---'\___
             .' \\|     |// '.
            / \\|||  :  |||// \
           / _||||| -:- |||||_ \    
          |   | \\\  -  /// |   |
          | \_|  ''\---/''  |_/ |
          \  .-\__  '-'  __/-.  /
        ___'. .'  /--.--\  `. .'___
     ."" '<  `.___\_<|>_/___.' >' "".
    | | :  `- \`.;`\ _ /`;.`/ - ` : | |
    \  \ `_.   \_ __\ /__ _/   .-` /  /
=====`-.____`.___ \_____/___.-`___.-'=====
                  `=---='

All directories in this repository are named exactly after the titles of the corresponding research papers in which the related materials were used.
This naming convention was intentionally maintained to ensure transparency and traceability. By copying and pasting a directory name into a search engine, you can directly locate the associated published paper or preprint. This approach facilitates verification, citation, and cross-referencing of the research work presented here.

## EAP-OCRA: Policy-Driven Flexible Secondary Authentication for 5G

[ProVerif models](./EAP-OCRA%3A%20Policy-Driven%20Flexible%20Secondary%20Authentication%20for%205G/candidate/)

### Table V: query and model mapping

Paths are relative to the linked directory. Replace `N` with the assurance level (1–4). Each result applies to the query and conditions in its row.

| Query | Property | Model | L1 | L2 | L3 | L4 |
|---|---|---|:---:|:---:|:---:|:---:|
| Q0–Q3 | Honest-session secrecy of KS, KC, MSK and EMSK | `normal-data/LN.pv` (phase 1) | True | True | True | True |
| Q4 | UE authenticates the server | `normal-data/LN.pv` | True | True | True | True |
| Q5 | Server authenticates the UE | `normal-data/LN.pv` | True | True | True | True |
| Q6–Q9 | Freshness ordering under joint reuse of SID, QC and QS across sessions | `reuse/LN.pv` | False | True | True | True |
| Q2–Q3 (phase 2) | Perfect forward secrecy of MSK and EMSK | `normal-data/LN.pv` | False | False | False | True |
| Q10 | KCI: UE authenticates the server after UE-side disclosure | `kci-data/LN-UE.pv` | False | False | False | True |
| Q11 | KCI: server authenticates the UE after server-side disclosure | `kci-data/LN-AAA.pv` | False | False | False | True |
| Q12 | Injective agreement on context, fixed level, ordered nonce pair and MSK | `normal-data/LN.pv` | True | True | True | True |

In `normal-data`, the queries appear in this order: Q0–Q3, the two phase 2 secrecy checks, Q4, Q5, Q12, then Q6–Q9. With fresh session identifiers and nonces, Q6–Q9 hold at all four levels. Table V uses the separate `reuse` models for these four queries.

For key-compromise impersonation (KCI), both exposure scenarios disclose the shared key. At L4, Q10 additionally discloses the UE signing key and Q11 the server signing key. The no-disclosure controls (`kci-data/LN-control.pv`) check both directions. Each KCI file ends with two reachability checks: a false result for `not event(...)` means that the corresponding acceptance event is reachable.
