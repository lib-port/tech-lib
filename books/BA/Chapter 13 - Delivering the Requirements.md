# Chapter 13: Delivering the Requirements

Delivering requirements turns a business need into an operational solution. Changes may involve processes, staff responsibilities and skills, organisational structures, and technology. These elements are interdependent. Software creates little benefit if the procedures, training, and responsibilities needed to use it are missing.

Business change connects strategic alignment, requirements definition, design, implementation, and benefits realisation. The business case explains the proposed investment and provides a basis for comparing expected benefits with actual results.

## Context and delivery choices

Delivery decisions depend on organisational culture, external pressures, business priorities, project drivers, and constraints such as time, funding, resources, and standards. A regulated or safety-critical environment may require precise early requirements and coordinated implementation. Competitive pressure may favour rapid delivery of selected capabilities.

Priorities can conflict. Improving customer service may take precedence over reducing costs, while a compliance deadline may determine release timing. Different projects within the same organisation can therefore require different delivery arrangements.

The lifecycle sets out the stages of work. The approach supplies methods and standards. Roles, deliverables, and techniques support both. Their selection should reflect the project's circumstances.

Development and release are separate decisions. Requirements may be defined in advance or refined through exploration. The resulting solution may enter operation through one complete changeover or several releases. Existing systems and operational dependencies can constrain these choices.

## Lifecycle options

Software development lifecycles organise work from feasibility through development, deployment, and operation. Their principles also apply to wider business change, such as exploring new processes iteratively or introducing them in stages.

| Lifecycle | Main features | Benefits and limitations |
| --- | --- | --- |
| Waterfall | Feasibility, analysis, design, development, testing, and implementation proceed sequentially, with review and approval between stages. | Clear control and quality checks support management. Extensive reviews can delay delivery, while changes may require revisions across several earlier outputs. |
| V model | Development stages are linked to corresponding tests. Requirements establish acceptance criteria, design informs system testing, and modules undergo unit testing. | Testing has an explicit basis. The extended model also links the business case to a later benefits review, while retaining waterfall's dependence on early definition. |
| Incremental | Overall requirements and design are established first. Successive releases then undergo development, testing, and implementation. | Urgent capabilities arrive earlier. Repeated releases can increase costs and require regression testing to check that additions have not disrupted existing functions. |
| Iterative | Detailed requirements and the solution evolve through repeated cycles, often using prototypes. | Feedback supports adaptation. Weak overall design, insufficient documentation, or neglected quality requirements can produce a fragmented solution. |

Iteration concerns how a solution develops. Incremental delivery concerns how it is released. They can be combined, but they are distinct.

Linear lifecycles can struggle when requirements are uncertain or business conditions change quickly. Iterative work also has limits. Complex rules and legal constraints may need accurate early definition, and frequent releases can burden users. Every software release needs compatible processes, responsibilities, and skills.

Early agreement does not guarantee complete understanding. Staff entering an unfamiliar business area may be uncertain about detailed rules or recovery arrangements. Conversely, iterative work still needs an overall design and traceability, linking delivered features to the requirements they fulfil. This helps keep the solution coherent.

## Agile development and implementation

Agile development combines collaboration, prioritisation, timeboxed iterations, evolutionary development, empowered teams, incremental delivery, continuous testing, and learning from experience. Close involvement from business representatives helps technical teams clarify needs and assess emerging solutions.

A timebox fixes the period available for an iteration. Teams organise their work within that limit, protecting essential requirements by deferring less urgent features where necessary. Testing continues throughout development, sometimes with automated support. Experience from unsuccessful attempts can improve subsequent decisions.

An initiative begins by investigating the business need and evaluating options, including costs, benefits, impacts, and risks. High-level requirements then inform a product or solution backlog, a prioritised collection of work items, which is maintained and reprioritised as understanding develops.

Release planning selects functional requirements, which describe what the solution does, and non-functional requirements, which specify qualities such as performance, security, and usability. Iterations elaborate requirements, design and build the solution, test it, and evaluate the result.

Deployment includes operational preparation, such as data migration, documentation, training, installation, and service handover. Subsequent evaluation checks performance and business outcomes. Feedback may change the backlog, release plans, or proposed solution. A benefits review identifies further action when expected gains have not been achieved.

Scrum organises work into timeboxed sprints. A self-organising team develops the product, a Scrum Master helps remove obstacles, and a product owner governs backlog priorities. Planning, brief daily meetings, and assessment of completed work support coordination and learning. Agreed readiness criteria help prevent unclear items entering development, while a shared Definition of Done establishes quality expectations.

A planned deployment may draw on work completed over several sprints. Working software still needs adequate scenario coverage and documentation to support reliable operation and future maintenance.

The Unified Process also combines iterative development with increments, using Unified Modeling Language models to explore requirements. Increments may support phased releases or a complete deployment.

## Requirements and priorities

When requirements can evolve and business representatives remain available, user stories, use cases, scenarios, and prototypes support exploratory discussion. Limited access to business staff, or a need for advance agreement, increases the importance of detailed requirements documents, process models, and data models.

Prioritisation allocates limited time and funding. Teams need shared definitions and agreement on priorities. MoSCoW distinguishes four categories:

- Must have requirements are essential to a usable release.
- Should have requirements are important but may be deferred, sometimes with temporary workarounds.
- Could have requirements are desirable and can be omitted when essential work needs more time.
- Won't have this time requirements are explicitly excluded from the current delivery period and considered later.

Priorities can change between releases, especially as deadlines approach. The same categories can guide process documentation and staff development. Use cases can help divide a solution into practical releases and distinguish essential scenarios from alternatives.

## Buying packaged software

Commercial off-the-shelf software offers an alternative to bespoke development. Shared development costs can reduce expenditure, and an existing product can shorten implementation. Vendors may provide standard support, maintenance, and updates.

Vendor updates can include responses to legislative changes, with their development costs shared across customers. Standard support arrangements may also reduce the need for a dedicated internal team.

However, a package rarely fits every requirement. The organisation may need to adapt its processes or fund customisation, reducing potential savings. Competitors can buy similar capabilities, although configuration and effective implementation may still support differentiation.

Package selection therefore benefits from requirements focused on necessary capabilities and outcomes, with fewer assumptions about detailed operation. Performance, security, and other quality requirements still need explicit attention. Successful adoption depends on aligning business procedures with the product.

## Roles, deliverables, and business readiness

Responsibilities vary with scope and delivery arrangements. A project may need a manager, business analyst, product owner, architect, developer, and tester. Complex integration or data structures may require specialists. Process improvement alone may need fewer technical roles.

The business analyst helps establish needs, clarify requirements, assess changes, and connect business staff with technical specialists. The role extends into acceptance, implementation, and benefits review. The sponsor provides resources, while business staff explain operational needs and assess the solution. Agile work requires their continuing collaboration.

During development, analysts explain business rules and stakeholder perspectives, examine alternative scenarios, and assess the effects of proposed changes. They also help define processes and job roles needed for deployment. Architects oversee coherence across the solution's different elements.

Deliverables may include requirements records, process and role definitions, training materials, models, prototypes, and software. Their value depends on purpose. Documentation should support shared understanding, operation, and maintenance, while reflecting relevant standards.

Techniques should also fit the work. Formal modelling supports reviewed requirements, while prototypes, wireframes, scenarios, and user stories help exploration. Models can preserve an overall view in Agile projects and expose omissions or inconsistencies. Organisational templates and tools can support consistency, provided their outputs contribute to the intended business outcomes.
