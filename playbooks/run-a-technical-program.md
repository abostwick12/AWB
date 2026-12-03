# Run a technical program

Use the smallest part of this guide that fits the assignment. Anchor technical work to an outcome someone can experience. On a marketplace product, one group’s smoother workflow can create extra steps for another group or for the people supporting them. For an internal platform, consider both its maintainers and the teams migrating onto it. Verify which perspectives matter for the actual program.

## Frame the decision

Give Andrew the choice in plain language, why it matters now, and who can decide. Separate observations, assumptions, and the recommendation. Ask the relevant specialists to validate technical claims. If two teams use “ready” differently, translate each definition into a condition both can observe.

| Include in a decision brief | What makes it useful |
| --- | --- |
| Outcome and decision | Someone can tell which path is being chosen, who benefits, and what happens if the decision waits. |
| Options and tradeoffs | Include viable alternatives and the cost of waiting when relevant. Make added work, reversibility, and operational load visible. |
| Evidence and uncertainty | Point to the dated enterprise record. Identify one unknown that could reverse the recommendation and who can verify it. |
| Ownership and checkpoint | Distinguish the decision owner from the people doing the work. Record an accepted decision, its rationale, and the condition for revisiting it. |

## Turn a dependency into a conversation

“Waiting on engineering” offers Andrew little to work with. Identify the producer, consumer, exact deliverable, and acceptance condition. Check whether the producer has committed to a date and whether the consumer’s need-by date is still valid. Capture the impact of a miss and the last point at which an alternative remains viable. Where owners disagree, represent each account fairly and surface the decision.

**Illustrative dependency note**

“The consuming team needs a versioned interface contract to start compatibility testing. The producer has a draft and still needs a reviewer. The two teams agree on the fields. They have not agreed on when the contract becomes stable. I’d ask the interface owner whether the draft can be frozen for the pilot and have the consumer confirm that is enough to test.”

## Review readiness from the receiving side

Ask what someone must be able to do on day one. Trace a representative user path and an important failure path. Gather the evidence appropriate to the change, which may include compatibility results, pilot feedback, operational signals, support readiness, or the ability to pause and recover. Bring the unresolved conditions and exposure to the accountable decision owner. Use the organization’s actual launch process in live work.

A release can be technically complete and still leave operators unable to recognize a failure or users unable to adopt the change. Ask who will notice a problem, who can respond, and what would trigger a pause. After release, compare observed use and downstream burden with the intended outcome. If improvement is uncertain, say what observation would settle it.

## Keep program reviews worth attending

Before a review, identify the one cross-team question that benefits from having people together. Gather routine status asynchronously when it is already documented. During the review, surface the tradeoff and invite the person closest to the constraint to describe it. Afterward, capture what was decided, who accepted the next action, and when the team will see whether it worked.

If Andrew asks for a weekly brief, lead with what changed enough to deserve his attention. Follow with decisions due, dependencies at risk, and commitments to follow up. Avoid turning an incomplete record into a confident status color. “Delivery date unconfirmed because the consuming team has not tested the change” gives him something he can act on.
