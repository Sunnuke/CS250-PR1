# Grant Phillips

## Risk 1 — Quiz History shows answers from the wrong attempt

Given that the inherited Quiz History currently saves scores and the new
review feature needs to save answers for each attempt, then there is could be a problem
that when one attempt is opened, answers from a different attempt might appear.

- Category: Technical
- Probability: 0.50
- Impact: 2 (Critical)
- Cost: 2 days
- Exposure: 0.50 × 2 = 1.00 day

## Risk 2 — Answer storage and review use different formats

Given that my other teammates may build the answer saving logic and the
review screen, then there is concern that they could use different data
formats and end up having to redo the work to connect both parts.

- Category: Project
- Probability: 0.40
- Impact: 3 (Marginal)
- Cost: 1.5 days
- Exposure: 0.40 × 1.5 = 0.60 day

## Proposed RMMM for Risk 1

- Owner: Grant Phillips (pending team confirmation)
- Response: Mitigate
- Mitigation: Agree on how answers will be linked to each quiz attempt.
  Complete two quizzes with different answers, then open each attempt
  from Quiz History and verify that it shows its own answers.
- Monitoring: The trigger is a Quiz History entry showing answers from
  a different attempt.
- Management: Hold the release, fix how answers are matched to attempts,
  and rerun the two-attempt check before releasing.
- Status: Open

## AI disclosure

I used ChatGPT to help draft and my risk statements and check over my plan.