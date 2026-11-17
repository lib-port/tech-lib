# Chapter 6: Modelling the Business Context

Agile principles apply to organisational change as well as software development. Collaboration with customers, early delivery of benefits, and alignment with business goals connect agile working with business analysis. Business analysts investigate the causes of problems and help organisations adapt their processes, structures, and capabilities.

## Organisational agility

Organisational agility is the ability to respond quickly to internal or external pressures. It requires analysis at strategic, tactical, and operational levels. Proposed changes need to support organisational direction, critical success factors, and key performance indicators.

Understanding the business domain, working practices, and strategic goals helps analysts assess constraints and identify suitable options. External pressures include technological developments, changing customer expectations, demographic shifts, and competitors' actions. Early analysis of a proposed change examines its drivers, objectives, and alternatives, helping avoid unnecessary expenditure and select a solution that offers business benefits.

## Strategy and capabilities

Strategy connects internal capabilities with external conditions. Business analysts contribute insights but more often define the tactical and operational changes needed to implement strategy. Several techniques support this work.

| Technique | Purpose |
| --- | --- |
| PESTLE analysis | Examines political, economic, social, technological, legal, and environmental influences. |
| Porter's five forces | Examines competition, buyer power, supplier power, potential entrants, and substitute products. |
| MOST analysis | Assesses the clarity, coherence, and communication of mission, objectives, strategy, and tactics. |
| Resource audit | Assesses physical, financial, and human resources, together with reputation and goodwill, knowledge, and information. |
| SWOT analysis | Connects internal strengths and weaknesses with external opportunities and threats. |

These assessments require regular review. Changes identified through SWOT can prompt revisions to MOST, keeping organisational direction aligned with circumstances.

Business architecture provides context for change. Value streams show the activities that collectively deliver value to customers. Capability maps identify the abilities needed to perform those activities. Reusing existing capabilities or independent components, such as payment processing, can support faster adaptation.

Capabilities encompass skills, information, working practices, technology, and communication channels. Developing a missing capability can therefore require changes across the business. The POPIT model supports a whole-system view, helping analysts identify gaps, opportunities for reuse, and the wider effects of proposed solutions.

## Choosing useful models

Models simplify reality to make selected features easier to understand. Creating them encourages collaboration, while the resulting diagrams communicate information. They support systematic analysis, reduce ambiguity, reveal risks, and help break complex goals into manageable parts.

The appropriate model depends on its audience, purpose, required detail, and expected lifespan. An informal rich picture can bring people, processes, documents, and IT systems into one view. Formal models usually concentrate on a particular perspective. Temporary sketches can support discussion, while models needed throughout delivery should remain accessible and current.

Agile modelling develops sufficient detail when it is needed. Early models establish direction and priorities. Later elaboration supports immediate decisions, avoiding unnecessary detail and maintenance.

The Functional Model Map distinguishes organisational, application, and component perspectives. A black box view shows external interactions, while a white box view exposes internal features or workings. Goal levels range from broad organisational summaries through end-to-end processes and individual user tasks to reusable sub-goals. The lowest level, comparable to lines of code, is unsuitable for modelling in this approach. Each model needs a clear purpose rather than a place in every possible category.

Process maps and activity models suit broad summaries. Process models, business use cases, epics, and context diagrams describe process-level goals. System use cases, user stories, and personas address individual users' needs.

## Main modelling techniques

Different techniques illuminate different aspects of the business system.

| Technique | Contribution |
| --- | --- |
| Business process map | Shows the major process areas that collectively deliver a service. Porter's value chain can help identify these areas and locate opportunities for improvement. |
| Value stream diagram | Shows the steps involved in producing a product or delivering a service, highlighting where value is added and where waste occurs. It can represent physical activities or information flows. |
| Business activity model | Represents a stakeholder's view of the activities a business system needs. It covers planning, enabling, doing, monitoring, and controlling, helping expose gaps and inefficiencies. |
| Business process model | Shows a triggering event, participants, tasks, and outcome, usually through swim lanes. Comparing current 'as is' and proposed 'to be' processes helps identify bottlenecks, duplication, and required changes. |
| Business use case model | Defines the system boundary, interacting actors, and business features required to achieve goals. It establishes scope without deciding whether delivery will involve people, technology, or both. |
| Business epic | Expresses a broad business feature and goal from an actor's perspective. Further analysis divides it into smaller requirements and tests feasibility. |

For a training provider, a process map connects course development, bookings, delivery, promotion, and customer support. An activity model also includes planning, resources, monitoring, and corrective action. A detailed process model shows responsibilities and handovers when a customer requests a bespoke course. These views connect the overall service with the work needed to deliver it.

Planning establishes performance measures, monitoring checks results, and controlling activities prompt corrective action. Enabling activities provide the resources required for the primary work.

## Connecting goals with delivery

Business use cases link features to goals and priorities. Their goals should support organisational success factors and performance measures. A goal may require revised processes, structural changes, software, or a combination. Where a sub-goal requires software, a system use case can be derived without confusing business needs with detailed functional requirements.

Business epics capture the actor, required feature, and intended outcome. Their justification, benefits, costs, risks, and organisational impact inform priority. Mapping epics to an overview or business use case diagram keeps individual requirements connected to the wider system.

Across incremental delivery, high-level models help teams recognise dependencies and maintain shared direction. Formal records suit designs that must be retained, while informal models support exploration. Their usefulness depends on selecting the perspective and detail needed for the decision at hand.
