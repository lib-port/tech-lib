# Chapter 15: Planning and Managing Iterations

## Iterations, increments, and goals

Agile development organises work into repeated cycles of planning, implementation, monitoring, and review. Iterative development refines a solution through successive cycles. Incremental delivery adds usable features or qualities in successive parts. An iteration can produce working software without providing enough functionality for deployment, so a release may require several iterations.

Iterations operate at different levels, from daily coordination to delivery cycles, project phases, and major releases. Delivery iterations commonly last two to four weeks. Scrum calls them sprints. Other approaches, including Kanban, can organise releases around completed work rather than fixed periods.

Each iteration needs a goal expressed as an outcome valuable to the customer. A goal such as enabling credit card purchases gives clearer direction than an iteration number. Selected work should contribute to that outcome, while iteration goals support release goals and wider business objectives.

Goals and priorities influence one another. High priority stories may suggest an iteration goal, while a clear goal may raise the priority of related stories. Regular checks help reveal disagreements among stakeholders or a drift from the project's purpose. Early recognition allows correction, reconsideration of broader goals, or cancellation before further expenditure.

Misalignment needs prompt attention when different stakeholders set iteration and project goals. Those responsible for the broader goals need to know when delivery threatens contractual commitments or dependencies on other projects.

## Preparing and planning the work

The product backlog records requirements, user stories, and other proposed work. User stories describe capabilities from the user's perspective. The iteration backlog contains the items selected for the immediate cycle. Planning requires an ordered backlog, realistic knowledge of available capacity, and enough understanding to estimate the work. Detailed preparation concentrates on near-term requirements because later needs may change.

Backlog refinement prepares upcoming items. Iteration planning selects the work and establishes an achievable goal. Requirements elaboration then supplies the detail and acceptance criteria needed as each item begins. Acceptance criteria describe the conditions an item must satisfy.

Before regular delivery starts, a team may need to establish its environment, skills, initial backlog, and essential architecture. This preparation is sometimes called 'sprint 0', although it is not a formal part of Scrum. Its purpose is to enable delivery with sufficient preparation, without extending into unnecessary upfront design.

The whole team and relevant business representatives participate in iteration planning. The product owner represents business priorities. Planning follows the previous iteration's review so that feedback and lessons can influence the next commitment.

Selection begins with the highest priority items and continues within available capacity. Oversized stories are divided into smaller, useful outcomes. A mix of priorities provides contingency because less essential work can be deferred if capacity proves insufficient. The team then identifies and estimates tasks, beginning with the highest priority stories.

Task estimates draw on the team's collective experience and account for differences in skills. Planning also checks what previous iterations actually delivered and incorporates agreed improvements from the retrospective.

A spike is a short investigation into an unclear requirement or technical uncertainty. It supplies information needed for a decision or estimate but consumes capacity without directly delivering a usable feature. Spikes therefore need a defined purpose and limited duration.

Unrealistic plans can result from absent customers, dominant participants, optimistic estimates, neglected backlogs, or overlooked leave and training. Shared participation and explicit capacity checks reduce these risks.

## Using velocity carefully

Velocity records how much work a team completes during an iteration, often in story points. Past delivery helps estimate suitable workloads and, where the backlog is sufficiently understood, likely project duration. Forecasts can improve as representative work provides evidence.

For example, completing eight stories worth 45 points from a plan of 11 stories worth 60 points gives an observed velocity of 45 points. The completed work provides the basis for subsequent estimates. Planning against the original commitment alone would overstate demonstrated capacity.

Story points express a team's estimates of the relative size of work. They do not provide a common scale for comparing teams, and changes in membership can require recalibration. Forecasts become less reliable when requirements, assumptions, or working conditions change substantially.

Velocity remains useful for planning the next iteration even when the total project size is uncertain. It needs a consistent basis in completed, accepted work. Investigations, management activity, and unfinished stories should not automatically be counted as delivered value. Capacity must still accommodate necessary activity outside the chosen measure.

## Refining the backlog and managing change

Refinement keeps the product backlog relevant by reassessing priorities, removing obsolete items, adding new requirements, and checking estimates. Large or unclear high priority stories may need splitting, elaboration, or investigation. The product owner, business stakeholders, and analysts contribute without requiring the whole team at every discussion.

Changes need to preserve coherence across the product, including features already delivered. They also need to respect agreed scope, financial limits, and release goals. Where a contract fixes the amount of work, additions may require equivalent removals. Changes beyond agreed constraints require appropriate change control.

Short iterations provide frequent opportunities to redirect effort. Limiting advance detail reduces wasted work when requirements change. Completed software also needs sufficient testing, integration, documentation, and support for its intended use. Deferring these activities can prevent a clean stopping point even when the visible features appear complete.

The team also checks during delivery whether its goal remains desirable and achievable. Significant change can justify abandoning an iteration, making short cycles useful for limiting the immediate work exposed to that decision.

## Coordinating and monitoring delivery

An agile board makes work visible and helps the team organise itself. Tasks commonly move through 'To do', 'Work in progress', 'To verify', and 'Done'. A story is complete only when its tasks are finished and the agreed Definition of Done is satisfied.

Limits on work in progress can encourage team members to clear blocked or nearly completed tasks before starting more work. The board can reveal skill shortages and uneven workloads. Concentrating effort on high priority stories reduces the risk of finishing less valuable work while essential outcomes remain incomplete.

A daily stand-up, usually limited to 15 minutes, coordinates the team around completed work, immediate plans, and impediments. It supports discussion among peers. Detailed problem-solving follows afterwards, allowing the meeting to remain brief.

Team members resolve dependencies together and escalate obstacles that continue to prevent progress.

Boards show the current position, while burn charts reveal progress over time.

| Measure | What it shows | Main limitation |
| --- | --- | --- |
| Story-based burndown | Remaining stories or story points within an iteration | Large unfinished stories can conceal substantial activity. |
| Effort-based burndown | Estimated task hours remaining | Falling effort does not necessarily indicate completed customer outcomes. |
| Burnup | Cumulative completed work against total release or project scope | Delivery forecasts depend on reliable measurements and assumptions. |

Small, useful stories provide clearer evidence of delivery than many large stories started simultaneously. Effort estimates need regular updates. Burnup charts can show how changed scope or delivery rates affect expected completion, supporting decisions about time, resources, and scope.

## Reviewing outcomes and improving teamwork

The iteration review demonstrates the delivered product to the customer or product owner, who assesses it against acceptance criteria. Demonstrations focus on functionality and the user experience, with enough explanation to support meaningful feedback. New ideas can change the backlog, while defects are recorded for attention. Feedback needs to be captured and addressed.

The retrospective examines how the team worked. It provides a protected setting for direct team members to discuss successes, difficulties, and improvements. Retrospectives normally follow iterations and may also follow major releases, project completion, or disruptive events.

Effective retrospectives gather evidence, identify patterns, and select two or three manageable changes. Specific examples make problems easier to understand than broad accusations. Good facilitation gives everyone an opportunity to contribute and concentrates attention on changes the team can influence.

A no-blame culture supports honest discussion. Poor preparation, dominant speakers, defensiveness, and excessive improvement lists can undermine it. Anonymous feedback or restricted attendance may help where participants cannot otherwise speak openly. Important improvements belong in the backlog with sufficient priority and capacity for implementation.

Review also includes decisions about whether the team's skills and size suit the next iteration and whether further development remains worthwhile. Specialist advice or training may be needed. A customer may already have a satisfactory product, allowing development to end and the team to move to higher priority work. This flexibility depends on completing necessary quality, technical, documentation, and support requirements.

Where releases are based on completed goals rather than fixed periods, explicit release criteria provide a similar decision point. Different goals can take different lengths of time. Continuous flow still benefits from deliberate reflection and clear opportunities to reassess priorities.

## The contribution of business analysis

Business analysis connects delivery decisions with customer needs and organisational goals. Its skills are useful throughout an iteration, whether supplied by a dedicated analyst or shared across the team.

Analysts help clarify requirements, prioritise work, divide stories into useful outcomes, and maintain a coherent backlog. They describe needs without prematurely prescribing solutions. Their facilitation skills support planning, demonstrations, and retrospectives, particularly where business and technical participants interpret requirements differently.

The role extends beyond individual features. Complex projects can involve strategic requirements, dependencies, integration, rollout, and business readiness. Analysts help coordinate these elements and explain agile delivery to wider programme participants. They can also support communication when customer representatives have limited availability.

Effective analysis helps ensure that completed software contributes to usable business change. Clear goals, sound requirements, and continuing feedback connect the team's immediate work with the outcomes the organisation seeks.
