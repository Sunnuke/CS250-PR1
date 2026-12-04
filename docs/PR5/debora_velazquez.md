Debora Velazquez

Risk 1 → Shared history format is not coordinated

Given that four teammates are changing the quiz history feature under a short deadline, then there is concern that one teammate could change the saved attempt format without updating the history page, review page, or tests, causing integration work to be redone.

Category: Project  
Probability: 0.60  
Impact: 2 (Critical)  
Cost: 2 days  
Exposure: 0.60 x  2 \= 1.20 days

Risk 2 → Older history entries may not support answer review

Given that the inherited Quiz History stores completed attempts with score information and older records may not contain selected answers, then there is concern that the new review page could display blank or misleading answers when a user opens an older attempt.

Category: Technical  
Probability: 0.50  
Impact: 3 (Marginal)  
Cost: 1.5 days  
Exposure: 0.50 x 1.5 \= 0.75 days

Proposed RMMM for Risk 1

Owner: Debora Velazquez  
Response: Mitigate  
Mitigation: Agree on one saved-attempt format before coding. Document the fields needed for the attempt ID, questions, selected answers, correct answers, and score. Ask each teammate to test against the same example record before merging.  
Monitoring: Watch for a pull request that changes the history data format without updating the review page or tests, or for a saved attempt that the review page cannot read.  
Management: Pause the merge, compare the changed format with the agreed example record, update the affected page and tests, and rerun the two-attempt acceptance test.  
Status: Open

AI disclosure

I used ChatGPT to help with risk statements.