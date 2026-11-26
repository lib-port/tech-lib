# Chapter 12: Validating and Managing Requirements

Requirements define the features and characteristics a business solution must deliver. Validation confirms that they reflect business needs. Requirements management preserves their identity, relationships, and history from origin to delivery. Both apply to business requirements documents (BRDs) and product backlogs. The level of formality depends on the project, organisational standards, and the complexity of the requirements.

## Validation and agreement

Business stakeholders check that requirements are clear, correct, consistent, and unambiguous. These checks establish business agreement beyond the analysts' initial assessment. Technical and project specialists contribute complementary perspectives.

| Reviewer | Main responsibility |
| --- | --- |
| Business sponsor | Alignment with business objectives and project scope. |
| Business owners or representatives | Accurate expression of business needs. |
| Business experts | Correct business practice. |
| Solution architect | Compatibility with the organisation's architecture. |
| Developers | Technical feasibility. |
| Testers | Testability. |
| Project office | Compliance with standards, policies, and review procedures. |

A chairperson manages the review, while a business analyst explains the requirements. Shared discussions help reviewers resolve differences. Focused individual reviews or reviews by section can accommodate limited availability and large documents.

Formal review can require substantial reworking and another review, allow approval after limited amendments, or approve the requirements immediately. The agreed set should be complete and suitable for delivery. Approval establishes a baseline for design and development. Subsequent changes require formal change and version control.

## Agile validation

Agile validation begins when stakeholders establish an outline solution and backlog, then continues through refinement. Initial user stories may be brief, but requirements selected for an iteration must be sufficiently defined for development.

Refinement can involve prototypes, scenarios, workflow models, and acceptance criteria. These techniques reveal omissions and clarify expected behaviour. Compound requirements may need division into smaller items, including security, accessibility, and usability requirements. Complex business rules may require specialist input and models of data, decisions, or processes. The depth of analysis depends on the requirement's complexity.

## Traceability and responsibility

Traceability connects requirements with their sources, business purpose, and outcomes. Its required extent needs consideration early in the project.

| Form | Connection |
| --- | --- |
| Horizontal, backward | A requirement or delivered feature to its source, supporting clarification and priority decisions. |
| Horizontal, forward | A requirement to its implementation, removal, or unresolved status. |
| Vertical | Solution requirements to business requirements and the organisation's strategy, objectives, policies, and values. |

Unfulfilled requirements remain visible in the backlog, while completed items are marked as done.

Each requirement needs a unique identifier. Cross-references connect related requirements and documents, reducing inconsistency and supporting analysis of proposed changes.

The source explains where a requirement originated and why it exists. The owner has authority over decisions affecting it. Representatives or product owners may act for business stakeholders, while major changes or disagreements may require the business owner's decision. Budget or deadline changes may lead owners to discontinue, delay, or reprioritise requirements.

## Configuration management

A configuration is a collection of items forming a deliverable or product increment. Configuration management records which versions belong together and identifies current approved versions, reducing the risk of using outdated or incorrect requirements.

Controlled items can include requirements, documents, models, releases, and prototypes. Each needs an identifier and version number. Drafts progress through review to an approved baseline. Secure storage and authorised revision protect that baseline, while approved amendments receive new version numbers.

Elaboration and change require different treatment. Details about how a solution fulfils a requirement can emerge without changing the requirement itself. Altering the defined requirement requires the applicable controls.

Agile projects also need records of each iteration's configuration. Prototypes may be baselined before demonstrations or at the end of a timebox, a fixed development period. Daily baselining is another option, although it can create unnecessary work. Records include the prototype, tests performed, and stakeholder comments. The frequency of control should suit the project.

## Change control

Business, regulatory, or competitive pressures can change requirements. Change control assesses and authorises proposed changes, while configuration management controls the affected items and versions.

The process follows four stages:

1. A change request records the proposal, its originator, and its justification.
2. An impact assessment considers affected items, implementation time, and cost.
3. Representative stakeholders review the effects, effort, and cost.
4. The designated approval authority decides whether the change should proceed.

Following approval, the configuration manager releases affected items for revision. Updated items receive new version numbers. Together, change control and configuration management maintain an audit trail showing what changed, why, and when.

## Software support

Software can support document creation, secure access, cross-references, online review, and version numbering. Specialist tools manage requirements directly, while integrated tools may also support development and testing. General-purpose tools can assist when supplemented by manual procedures. Effective management combines suitable tools with clear responsibilities and consistent controls.
