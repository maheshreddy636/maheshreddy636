[![Mahesh Reddy · Software, cybersecurity and machine learning](https://raw.githubusercontent.com/maheshreddy636/maheshreddy636/main/profile.jpg)](https://maheshreddy636.github.io/)

I’m Chittimutti Uma Maheshwar Reddy, a Computer Science and Engineering student at Karunya specializing in Cyber Security, class of 2028. I work with Java, Python and JavaScript. I’m looking for software engineering and security internships.

[Portfolio](https://maheshreddy636.github.io/) · [Résumé](https://maheshreddy636.github.io/Mahesh-Reddy-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/chittimutti-uma-maheshwar-reddy-8040313a1/) · [LeetCode](https://leetcode.com/u/UmaMaheshwarReddy_chittimutti/)

## What does a timestamp hide?

[**Signal Postmortem**](https://signal-postmortem.flowingaudio64.chatgpt.site/) shows which source lines survive four timestamp cleanup rules. In a 44-row server log, six readings reach 47. Keeping the first leaves three of them. Keeping the last leaves four.

Across **69,561 readings in seven public logs**, keeping the last value per timestamp would discard 23 rows. Every discarded value differs from its replacement.

| Inspect the evidence | What to look for |
| --- | --- |
| [Server latency](https://signal-postmortem.flowingaudio64.chatgpt.site/#server) | Twelve different readings have the same time. Keep only the last and the highest value survives. |
| [Machine temperature](https://signal-postmortem.flowingaudio64.chatgpt.site/#machine) | The clock jumps back 55 minutes. Sorting hides the jump. |
| [Open-source contribution to Numenta NAB](https://github.com/numenta/NAB/issues/376#issuecomment-7671837313) | My follow-up documents the second affected file with a Python reproduction. |

[Browser and CLI source](https://github.com/maheshreddy636/signal-postmortem) · [Full audit](https://github.com/maheshreddy636/signal-postmortem/tree/main/research) · [Automated checks](https://github.com/maheshreddy636/signal-postmortem/actions)

## Open-source pull requests

These links show my proposed changes, test cases and the current review status. I used AI assistance to prepare the patches.

| Project | What the change addresses |
| --- | --- |
| [PETL #934](https://github.com/petl-developers/petl/pull/934) | A conflict check drops the second 2 in a sequence of 1, 2, 2, 3. |
| [D3 DSV #117](https://github.com/d3/d3-dsv/pull/117) | A CSV with only a header produces a blank JSON line that breaks the reverse conversion. |
| [PrettyTable #593](https://github.com/prettytable/prettytable/pull/593) | A query with zero rows loses its column names when table borders are off. |
| [simplejson #414](https://github.com/simplejson/simplejson/pull/414) | Runnable examples show how nested arrays reach decoder hooks. |
| [Numenta NAB #415](https://github.com/numenta/NAB/pull/415) | Two datasets contain repeated timestamps that can hide distinct measurements. |

## Algorithms in Java

[**142 problems solved on LeetCode**](https://leetcode.com/u/UmaMaheshwarReddy_chittimutti/) · 81 Easy · 48 Medium · 13 Hard, as of 13 December 2026.

One example is Container With Most Water. Why can the shorter wall move inward? Any smaller width with the same short wall can only reduce the area or leave it unchanged. The [tests](https://github.com/maheshreddy636/java-basic-programs/blob/main/tests/TwoPointerChecks.java) compare the [Java implementation](https://github.com/maheshreddy636/java-basic-programs/blob/main/TwoPointerLab.java) with direct calculations on 19,531 arrays.

How many distinct timestamps repeat **within a given range of rows**? [Repeat Queries](https://github.com/maheshreddy636/java-basic-programs#repeat-queries) tracks the second most recent occurrence of each key in a Fenwick tree. The test suite compares 1,203,123 small ranges with direct counts. A separate Python check covers 707 queries on the public logs.

[Read the proof](https://github.com/maheshreddy636/java-basic-programs#why-a-fenwick-tree-works) · [Java implementation](https://github.com/maheshreddy636/java-basic-programs/blob/main/RepeatQueries.java) · [Test runs](https://github.com/maheshreddy636/java-basic-programs/actions)

## Where two spam filters disagree

[SMS Triage Lab](https://maheshreddy636.github.io/sms-lab/) compares two classifiers on the same 1,115 texts. At the selected cutoff, logistic regression catches seven more spam messages than Naive Bayes. Two of those 150 spam messages were caught only by Naive Bayes.

| Actual label | Both right | Only logistic regression right | Only Naive Bayes right | Both wrong |
| --- | ---: | ---: | ---: | ---: |
| Spam | 127 | 9 | 2 | 12 |
| Legitimate | 949 | 6 | 8 | 2 |

[Try cutoff 80](https://maheshreddy636.github.io/sms-lab/?cutoff=80) to see how five fewer false alarms come at the cost of five more missed spam messages.

[Training pipeline](https://github.com/maheshreddy636/CYBER_SECURITY_MINIPROJECTS/blob/main/sms-lab/train.py) · [Browser scorer](https://github.com/maheshreddy636/CYBER_SECURITY_MINIPROJECTS/blob/main/sms-lab/site/score.js) · [Reproducibility tests](https://github.com/maheshreddy636/CYBER_SECURITY_MINIPROJECTS/blob/main/sms-lab/tests/test_lab.py)

## Other work

- **[Rental search](https://github.com/maheshreddy636/real-estate-rag-search)** · A BM25 search over six sample listings. Each result quotes a sentence. The [query evaluation](https://github.com/maheshreddy636/real-estate-rag-search/tree/main/evaluation) shows what stricter matching loses.
- **[Two pointers in Java](https://github.com/maheshreddy636/java-basic-programs)** · Three linear scans checked against independent solutions on 19,531 small arrays. [Change the wall heights](https://maheshreddy636.github.io/#water) to see where rainwater collects.
- **[HTTP server](https://github.com/maheshreddy636/Developing_Server-Side_Application_Using_Node.js)** · A Node.js server with conditional requests. [Five HTTP exchanges](https://maheshreddy636.github.io/Developing_Server-Side_Application_Using_Node.js/) show when a browser can reuse a file.
