# Chapter 9: Prioritising the Work

Organisations usually have more proposed changes than their available time, funding, and skills can support. Prioritisation identifies which changes need attention first, which can wait, and which can be omitted. It applies to everyday improvements, business processes, products, and software. Effective prioritisation concentrates resources on business goals and supports early delivery of useful results.

Business stakeholders own priority decisions. Business analysts facilitate them by clarifying requirements, examining dependencies, and assessing the consequences of delivery or omission. Every technique involves judgement, so clear definitions and shared understanding are essential.

## Comparing prioritisation methods

Different methods emphasise importance, customer satisfaction, or the consequences of delay.

| Method | Basis and limitations |
| --- | --- |
| Simple priority levels | Categories such as high, medium, and low are accessible but subjective. Their meanings need agreement, and they do not establish delivery timing. |
| Kano | Dissatisfiers are features needed for success, satisfiers meet expressed needs, and delighters provide unexpected benefits. The categories focus on customer satisfaction but do not establish urgency. |
| $100 allocation | Stakeholders distribute an imaginary budget across requirements. Larger allocations indicate greater importance. Individual allocations can be averaged. The method encourages comparison but remains subjective and does not address timing directly. |
| Analytical Hierarchy Prioritisation (AHP) | Requirements are compared in pairs for relative importance and degree of difference. Mathematical aggregation produces a ranking. The method is systematic but complex and time consuming. It does not directly address timing. |
| Weighted Shortest Job First (WSJF) | Work is ranked by its estimated cost of delay relative to its size. It addresses timing but requires additional scoring and estimation. |

WSJF assesses business value, time criticality, and risk reduction or opportunity enablement independently. Time criticality includes deadlines and declining value. Risk reduction and opportunity enablement account for work that reduces risk or allows other activities to start or finish.

Requirements receive relative scores for each factor. The scores are added and divided by estimated job size. A higher ratio indicates greater cost of delay relative to the work involved, favouring valuable work that can be completed relatively quickly.

## Linking priorities to delivery with MoSCoW

Importance alone does not establish when a requirement is needed. MoSCoW links priority to an agreed iteration, release, or project. An iteration is a focused development period. A release makes a usable increment available to stakeholders and may require several iterations.

| Category | Meaning for the agreed delivery period |
| --- | --- |
| Must have | Essential to the delivery's success. Together, these requirements form the minimum set needed to meet its business objectives. |
| Should have | Important to the complete solution but capable of short-term deferral. Continued omission would leave the solution incomplete. |
| Could have | Valuable additions that can be omitted if time or funding is constrained. They may eventually be dropped altogether. |
| Want to have, but won't have this time | Recorded requirements explicitly excluded from the current delivery. They may be reconsidered later, become essential, or never be implemented. |

Deferral may reflect a later phase of business strategy, a forthcoming policy change, or the additional complexity a feature would introduce if included in the current release.

MoSCoW suits incremental delivery because later releases can extend an initially useful solution. Its application extends beyond software to products and business changes. For projects with one final delivery, an importance-based framework may be more suitable. Whatever the approach, the first release must fulfil its essential purpose. An incomplete feature set can be acceptable, but an unusable solution cannot.

## Managing scope and contingency

A mix of priorities allows an iteration's scope to accommodate uncertainty. If essential work takes longer than expected, lower-priority items can be deferred. If capacity remains, optional additions can provide further value. This flexibility disappears when every requirement is classified as essential.

With agreement between business and technical members, the team can remove should-have or could-have items from an iteration. Changing a must-have priority requires referral to the business sponsor and possibly other stakeholders. Decisions about optional work consider its relationship to essential features and its expected business benefit. Features that extend an essential capability may offer more value than unrelated additions.

## Breaking down requirements

Broad business goals can be decomposed into system requirements and detailed components. These parts do not automatically inherit the priority of the overall goal. An essential business requirement may include components that are essential immediately, needed later, or optional.

For example, a requirement to reflect corporate marketing policy may generate requirements for usability, navigation, information, and presentation. Assigning priorities at each level helps distinguish the capabilities needed for the next delivery from additions that can follow. Dependencies remain relevant when deciding what must be delivered together.

## Testing claims of urgency

Stakeholders often initially classify most requirements as essential. Analysts can help distinguish the minimum useful solution by examining business value alongside cost, complexity, effort, and delivery risk.

The minimum set depends on whether deferral would prevent the delivery from meeting its essential business objectives. Stakeholders can reassess priorities as the effort and risks become clearer.

One approach starts each requirement in the lowest category and requires justification for raising its priority. Another identifies what can be deferred, omitted, or postponed briefly before establishing the essential set. Identifying who will provide detailed information for a complex requirement can also clarify commitment and practical demands. Comparative ranking methods help distinguish items that otherwise appear equally important.

## Prioritising analysis and reviewing decisions

Early prioritisation reduces time spent investigating requirements that will later be deferred or removed. High-level business requirements and goals are defined first, then prioritised. Essential requirements receive detailed analysis and decomposition. Should-have requirements receive further investigation when it supports near-term delivery. Other requirements remain broadly defined until greater detail becomes useful.

New requirements are prioritised as they emerge. Their arrival does not automatically justify immediate implementation.

Reprioritisation generally occurs between iterations, preferably when planning the next release. This preserves a stable development focus while allowing future work to reflect new information. It differs from dropping agreed lower-priority work during an iteration under established scope rules.

After a release, outstanding should-haves may become must-haves. Optional or deferred requirements may gain importance as organisational goals or external conditions change. Further analysis may also reveal components with different priorities. Regular review keeps analysis and delivery aligned with current business needs while supporting useful results within available resources.
