# AI Engineering | Mock Interview Preparation

**Prepared by:** Dameion Dismuke  
**Focus:** Behavioral, leadership, project architecture, Agile delivery, and software engineering fundamentals  
**Format:** Approximately 30-second spoken answers  
**Status:** Scenario-based mock interview practice | December 30, 2026

## Purpose

This guide supports individual mock interviews, group mock interviews, and client interviews. The goal is to articulate technical decisions, individual contributions, business impact, and professional judgment through experience-based responses rather than memorized definitions.

The question sequence follows the provided *Group Mock Interview Behavioral and Situational Questions* document. Question 38 is absent from the original. Questions 46–56 convert the eleven software engineering topics on its final page into interview prompts. Additional follow-ups are included to support technical discussion.

**Preparation approach:** Past-experience responses use concise STAR narratives and direct past-tense action verbs. Technical explanations use present tense for general principles; situational leadership answers use decisive present tense. Project summaries reflect the previously described experience. Items marked **Practice case** are complete, realistic simulations based on the project domain, not records of actual incidents or client processes. They are written in the first person and past tense for mock-interview practice. Internal names, exact operational settings, confidential data, and unestablished business figures are omitted.

## Table of contents

- [Project experience overview](#project-experience-overview)
- [1. Behavioral and situational questions](#1-behavioral-and-situational-questions)
- [2. Career goals and motivation](#2-career-goals-and-motivation)
- [3. Communication and collaboration](#3-communication-and-collaboration)
- [4. Project-based questions](#4-project-based-questions)
- [5. Agile-based questions](#5-agile-based-questions)
- [6. Tricky leadership questions](#6-tricky-leadership-questions)
- [7. Fundamental software engineering questions](#7-fundamental-software-engineering-questions)
- [8. Additional technical follow-ups](#8-additional-technical-follow-ups)
- [9. Preparation plan and discussion checklist](#9-preparation-plan-and-discussion-checklist)

## Project experience overview

| Project | Role | Focus areas |
| --- | --- | --- |
| Electronic Arts (EA) | Lead Applied AI Engineer | Agent orchestration, retrieval-augmented generation (RAG), evaluation, governance, technical leadership |
| Capital One | Senior Generative AI Engineer | Enterprise RAG, hybrid retrieval, access controls, citations, evaluation |
| Medtronic | Senior Data Scientist | Alert prioritization, feature engineering, model comparison, patient-level validation, calibration |
| Roblox | Data Scientist | NLP, BERT-based moderation, classification, language drift, human review |
| PayPal | Data Scientist | Earlier data science experience; general data science discussion |
| KURAMA | Personal AI engineering project | Personal AI development goals, local prototypes, MCP and governance study |

Project descriptions are high-level interview summaries, not disclosures of proprietary source code, internal datasets, endpoints, or confidential business metrics. Personal projects and simulated cases are distinguished from client work.

---

## 1. Behavioral and situational questions

### 1. Tell me about a time when you had a conflict with a team member. How did you approach the situation, and what was the outcome?

**Practice case:** EA-style agent autonomy disagreement | Conflict resolution

During the design of a QA investigation workflow, a teammate favored allowing agents to choose tools without additional restrictions. I was concerned about unauthorized calls and unpredictable execution. I listened to his reasoning, compared the options against security and reliability requirements, and proposed scoped tool permissions with human approval for sensitive actions. We agreed on controlled autonomy, which preserved automation while limiting execution risk.

*Recall cue:* Listen, compare evidence, agree on boundaries.

### 2. Tell me about a significant mistake you made at work. How did you take responsibility, resolve the issue, and ensure it didn't happen again?

**Practice case:** Capital One-style retrieval regression | Accountability

During RAG testing, I relied too heavily on semantic similarity and overlooked the effective date of a policy document. A test query retrieved an outdated policy. I took ownership, traced the retrieved candidates back to their metadata, and added effective-date filtering and a regression test with overlapping policy versions. The revised test returned the applicable policy. I learned that semantic relevance alone was insufficient for governed retrieval.

*Recall cue:* Similarity is not correctness; metadata and regression tests matter.

### 3. Describe a situation where you had to manage multiple competing priorities. How did you organize your time and ensure timely delivery?

**Project:** EA | **Competency:** Prioritization

At EA, my responsibilities included RAG development, agent orchestration, and evaluation. I prioritized work based on dependencies, business impact, and technical risk. Reliable retrieval and validated tool responses were foundational to expanding agent capabilities. I broke the work into smaller deliverables and aligned priorities with the team. This approach helped balance development progress with system reliability.

### 4. In your previous roles, how did you interact with stakeholders? Did you communicate directly with them or primarily through your manager?

**Project context:** EA and Capital One | Stakeholder communication

At EA, I translated game QA requirements into retrieval, orchestration, and evaluation decisions. At Capital One, the requirements involved policy accuracy, document access, and governance. My work connected business expectations with technical implementation. I communicated technical decisions in terms of reliability, risk, and delivery impact rather than focusing exclusively on model performance. I see direct stakeholder communication and manager alignment as complementary responsibilities.

*Practice detail:* A QA lead, product representative, and engineering lead are representative stakeholders for a mock discussion.

### 5. Tell me about a time when you failed to achieve an expected outcome. What did you learn, and how did it influence your approach going forward?

**Practice case:** Medtronic-style model comparison | Learning from failure

During an alert-ranking experiment, I expected a PyTorch sequence model to outperform a gradient-boosted baseline. The more complex model did not provide a meaningful improvement on the held-out patient set. I reviewed feature quality, calibration, and subgroup performance instead of adding model complexity. I retained the baseline as the reference model and documented the findings. I learned to judge experiments by validation evidence rather than architectural sophistication.

*Recall cue:* A negative experiment can prevent unnecessary complexity.

### 6. Describe a situation where you took the initiative beyond your assigned responsibilities. What motivated you, and what impact did it have?

**Project:** EA | Initiative and evaluation

At EA, I contributed to the evaluation harness alongside RAG and agent orchestration. I recognized that successful demonstrations did not establish production reliability. I developed repeatable evaluation checks for retrieval, tool execution, structured outputs, and failure handling. The harness provided a systematic way to assess behavior and identify regressions rather than relying only on subjective review. This reflected my focus on engineering quality beyond feature implementation.

### 7. Tell me about a time when you demonstrated leadership skills to motivate your team during a challenging situation.

**Practice case:** EA-style cross-component integration challenge | Technical leadership

During integration of a multi-agent QA workflow, retrieval and tool execution failures made it difficult to isolate the source of problems. I divided the investigation into component-level tasks, established clear output contracts, and encouraged engineers to share their findings through short technical discussions. I also worked directly on orchestration and evaluation. The team established a repeatable debugging process and reduced ambiguity about component ownership.

*Recall cue:* Create clarity, distribute ownership, support the team.

### 8. Describe a situation where you were assigned a task outside your area of expertise. How did you approach it and ensure successful delivery?

**Focus:** Software engineering to AI engineering | **Competency:** Adaptability

When I expanded from traditional software engineering into AI, I had to develop knowledge of embeddings, vector search, model evaluation, and agent orchestration. I studied the underlying concepts, built small prototypes, and tested individual components before combining them. I applied familiar engineering principles such as separation of concerns and interface design. That helped me develop practical AI engineering skills on top of my software development background.

### 9. Share an example of a professional goal you set for yourself. What steps did you take to achieve it?

**Focus:** KURAMA (personal project) | **Competency:** Professional development

I set a goal to develop the skills needed to design end-to-end AI systems, rather than focus on individual AI libraries. I studied cloud services, retrieval, and agent architectures, and started building local AI prototypes to apply those concepts. I also began planning KURAMA as a personal AI project. These steps gave me a more practical foundation for progressing toward AI architecture.

### 10. Tell me about a difficult professional decision you had to make. What factors did you consider, and what was the outcome?

**Project:** Capital One | **Competency:** Risk-based decision-making

At Capital One, an important design decision was allowing the RAG system to abstain when supporting evidence was insufficient. I considered the trade-off between answering more questions and the risk of providing incorrect financial policy information. We used retrieved evidence, citations, and abstention to support grounded responses. That design established a clear fallback when the system lacked sufficient evidence instead of forcing it to generate an answer.

### 11. Walk me through your problem-solving approach when dealing with a complex or unfamiliar issue at work.

**Project:** EA | **Competency:** Root cause analysis

At EA, I worked on RAG, orchestration, and evaluation as separate but connected components. When investigating a complex AI issue, I start by reproducing it and identifying expected behavior. I isolate retrieval, model reasoning, or tool execution, inspect the relevant evidence, and make a targeted change. I then validate the fix with regression tests. This keeps troubleshooting focused on the root cause.

## 2. Career goals and motivation

### 12. What is motivating you to explore new career opportunities at this stage of your career?

I want to combine my software engineering background with machine learning, generative AI, and agentic systems. I enjoy solving complex business problems and taking ownership of technical solutions. At this stage, I am looking for enterprise AI opportunities where I can remain hands-on while contributing to architecture, engineering standards, and technical direction.

### 13. What aspects of your work do you find most exciting and rewarding?

I enjoy transforming complicated business problems into working technical solutions. AI engineering combines software development, data science, experimentation, and architecture. I particularly enjoy understanding how individual components interact within a larger system. Seeing a solution reduce manual work or improve decision-making is especially rewarding to me.

### 14. What interests you most about this particular role, and how does it align with your career aspirations?

This role interests me because it combines hands-on AI development with solving business problems. My experience with RAG, agentic AI, machine learning, evaluation, and enterprise software engineering aligns with those responsibilities. I want to build scalable, secure, and reliable solutions while progressing toward AI architecture and technical leadership.

*Adapt:* Include one specific responsibility from the client's job description.

### 15. Tell me about a time when you missed a deadline. What contributed to it, how did you communicate it, and what did you do differently afterward?

**Practice case:** EA-style integration delay | Delivery accountability

An agent tool integration missed its planned demonstration because the external API returned payloads that did not match the expected contract. I communicated the delay and its impact, separated the blocked integration from the remaining deliverables, and introduced mocked responses for continued testing. After the API contract was resolved, I validated the integration again. I learned to validate external interfaces earlier and account for dependency risks during planning.

*Recall cue:* Communicate early, isolate the dependency, validate recovery.

### 16. Where do you see yourself professionally in the next five years, and what are you doing to get there?

I see myself working as a principal AI engineer or AI solutions architect, leading enterprise AI platform design while remaining involved in development. I am strengthening my understanding of cloud architecture, distributed systems, orchestration, governance, and evaluation. My goal is to guide solutions from business discovery through production deployment and ongoing improvement.

### 17. When was the last time you took a significant professional risk? What influenced your decision, and what was the outcome?

A significant professional risk was expanding my career from traditional software engineering into data science and AI engineering. I had a strong development foundation, but AI required additional knowledge of statistics, machine learning, and probabilistic model behavior. I invested time in learning and practical development. That decision broadened the types of problems I can solve.

## 3. Communication and collaboration

### 18. How do you deliver constructive feedback to colleagues, and how do you respond to critical feedback?

I focus feedback on the implementation rather than the individual. For example, in agent orchestration work, missing error handling can affect downstream execution. I explain the concern, its impact, and a practical improvement. When I receive feedback, I ask questions to understand the reasoning and adjust my implementation when appropriate. The goal is to improve the code and maintain a productive working relationship.

### 19. Can you share an example of collaborating with colleagues from diverse cultural, professional, or technical backgrounds to achieve a common goal?

**Practice case:** Medtronic-style cross-functional collaboration

During a healthcare alert-ranking project, I collaborated with data scientists, software engineers, and clinical subject matter experts. The technical team focused on predictive performance, while the clinical perspective emphasized missed alerts and false alarms. I explained calibration, subgroup performance, and threshold trade-offs using their practical consequences. We aligned the evaluation around alert reliability rather than a single accuracy score. That helped connect model decisions to the intended clinical workflow.

### 20. How do you establish trust and build rapport with team members when joining a new organization?

I begin by listening and understanding the team's existing processes, architecture, and challenges. I avoid suggesting major changes before understanding why earlier decisions were made. I build trust by delivering on commitments, communicating transparently, and supporting teammates. As I gain context, I introduce improvements supported by evidence. Consistency and reliability are essential to establishing trust.

### 21. How do you actively contribute to maintaining a positive, collaborative, and productive team environment?

I encourage knowledge sharing, respectful technical discussion, and collective problem-solving. When someone encounters a difficult issue, I help them understand the problem rather than automatically taking over. I promote clear documentation and constructive code reviews. I want engineers to feel comfortable asking questions, acknowledging mistakes, and contributing ideas.

### 22. How would you handle a developer who consistently underperforms despite receiving guidance and support?

My first step is a private conversation to understand whether the issue involves unclear expectations, skills, or workload. I establish measurable improvement goals, provide support, and schedule follow-ups. If the performance issue continues despite that support, I escalate through the established management process. My responsibility is to support the individual while protecting the team’s delivery commitments.

## 4. Project-based questions

### 23. Explain each professional experience, responsibilities, challenges, and contributions.

#### Electronic Arts | Lead Applied AI Engineer

**30-second narrative:** At EA, I worked on a multi-agent AI system supporting game QA investigations. My primary responsibilities were developing RAG, agent orchestration, and the evaluation harness. We used Amazon Bedrock, Claude, Titan embeddings, and OpenSearch to retrieve information and support investigations through controlled tool execution. I also contributed to architectural decisions involving security, reliability, structured outputs, and human review.

```mermaid
flowchart TD
    A[QA investigation request] --> B[Agent orchestrator]
    B --> C[RAG retrieval: Titan and OpenSearch]
    B --> D[Claude via Bedrock]
    B --> E[Scoped build API tools]
    C --> F[Validated investigation output]
    D --> F
    E --> F
    F --> G[Human QA review]
    H[Evaluation harness] -. evaluates .-> B
    H -. evaluates .-> F
```

| Dimension | Talking point |
| --- | --- |
| Business problem | Manual game QA investigations |
| Individual implementation | RAG, agent orchestration, evaluation harness |
| Technical leadership | Component boundaries, reliability and governance architecture |
| Infrastructure ownership | Contributed to design; implementation by responsible team members |
| Reliability | JSON Schema validation, bounded retries, explicit failure states |
| Security | Scoped permissions, controlled tools, human approval |
| Intended business value | Reduced investigation effort and improved consistency |

#### Capital One | Senior Generative AI Engineer

**30-second narrative:** At Capital One, I worked on an enterprise RAG solution for internal policy information. The pipeline normalized documents, preserved access and effective-date metadata, generated Titan embeddings, and indexed them in OpenSearch. Hybrid retrieval and reranking supplied evidence to Claude for grounded responses with citations. My focus included retrieval quality, evaluation, governance, auditability, and preventing unsupported answers.

```mermaid
flowchart TD
    A[Policy documents in S3] --> B[Lambda ingestion and normalization]
    B --> C[Titan embeddings and metadata]
    C --> D[OpenSearch index]
    E[User query and access context] --> F[Hybrid retrieval with filters]
    D --> F
    F --> G[Reranking]
    G --> H[Claude with supporting evidence]
    H --> I[Cited answer or abstention]
    J[Offline evaluation in Databricks] -. evaluates .-> F
    J -. evaluates .-> I
```

| Dimension | Talking point |
| --- | --- |
| Business problem | Reliable access to internal policies |
| Ingestion | S3, Lambda, normalization, metadata |
| Retrieval | Titan embeddings, OpenSearch, hybrid search, reranking |
| Governance | Document access, effective dates, citations, abstention |
| Evaluation | Offline evaluation and answerability tests |
| Intended business value | More reliable access to enterprise knowledge |

#### Medtronic | Senior Data Scientist

**30-second narrative:** At Medtronic, I worked on machine learning for healthcare alert prioritization. We engineered temporal features and compared gradient-boosted models against PyTorch sequence models. My focus included preprocessing, experimentation, patient-level validation, calibration, and performance analysis. Input quality and conservative fallback behavior were important because healthcare predictions require reliability and responsible handling of uncertainty.

```mermaid
flowchart TD
    A[Patient-related data] --> B[Temporal feature engineering]
    B --> C[Gradient-boosted baseline]
    B --> D[PyTorch sequence model]
    C --> E[Patient-level validation and calibration]
    D --> E
    E --> F[Alert prioritization]
    G[MLflow experiment tracking] -. tracks .-> E
```

| Dimension | Talking point |
| --- | --- |
| Business problem | Healthcare alert prioritization |
| Model comparison | Gradient boosting versus PyTorch sequence models |
| Validation | Patient-level splits, calibration, subgroup analysis |
| Experiment tracking | MLflow |
| Reliability | Input quality checks and conservative fallbacks |
| Intended business value | More effective prioritization of alerts |

#### Roblox | Data Scientist

**30-second narrative:** At Roblox, I worked on NLP-based content moderation using BERT. The objective was to identify potentially harmful content and improve moderation prioritization. The solution considered classification performance, reviewer thresholds, and changes in language patterns, including slang. Human reviewers remained involved. My focus was balancing classification accuracy with the risks of false positives and false negatives.

| Dimension | Talking point |
| --- | --- |
| Model | BERT-based classification |
| Deployment technology | Docker |
| Monitoring | Language drift and emerging slang |
| Human oversight | Reviewer thresholds and overrides |
| Intended business value | Improved moderation prioritization |

#### PayPal | Data Scientist

For general data science discussion, I focus on defining the business objective, understanding data quality, selecting a baseline, validating performance, and communicating findings to stakeholders. I keep the project-specific discussion at the level supported by my experience rather than assigning a particular model or dataset to this engagement.

#### Ownership and delivery discussion for every project

| Follow-up | Discussion approach |
| --- | --- |
| Team size and structure | Describe the functional roles and collaboration boundaries; avoid invented headcounts |
| Reporting and stakeholders | Explain technical communication and escalation responsibilities |
| Hands-on versus leadership percentage | Describe hands-on ownership and leadership responsibilities qualitatively |
| Individual versus team ownership | Identify personally implemented components and shared work |
| Day-to-day responsibilities | Prepare a representative working day |
| Decision-making authority | Explain who approved technical decisions |
| Business results | Explain the business objective and how effectiveness was evaluated; omit confidential figures |

### 24. Defend the technical decisions in each project.

#### 24A. Why Amazon Bedrock instead of directly integrating with Anthropic?

**Project:** EA

At EA, we selected Amazon Bedrock because it aligned with the AWS-based architecture and supported managed access to foundation models through AWS IAM. Direct Anthropic integration offered a different provider access model, but Bedrock fit the enterprise integration and governance requirements. The trade-off involved model availability, service dependencies, cost, and operational control. Security and integration were important factors in that architectural decision.

#### 24B. What alternatives did you evaluate?

**Project:** EA | Design rationale and representative alternatives

At EA, the architecture used Amazon Bedrock within an AWS environment. Its main benefits were managed model access and integration with IAM-based governance. Direct Anthropic API integration and self-hosted models are useful comparison points: the former offers direct provider access, while the latter offers greater infrastructure control at higher operational cost. The key selection criteria were security, integration effort, model quality, latency, and cost.

#### 24C. What were the cost, performance, security, and scalability trade-offs?

At EA, the managed model architecture reduced the need to host foundation model infrastructure, but introduced service quotas, usage costs, and provider dependencies. We addressed reliability and security through bounded execution, scoped tool access, and evaluation. Larger models also presented a trade-off between reasoning capability, latency, and inference expense. The design balanced these considerations against the QA investigation requirements.

#### 24D. Why JSON Schema validation instead of other mechanisms?

At EA, we used JSON Schema validation because LLM outputs were probabilistic while downstream components required predictable structures. The schema defined required fields, data types, and structural constraints. We validated responses before passing them downstream and handled invalid results through explicit failure paths and bounded retries. Unlike basic JSON parsing, schema validation checked the output contract, although separate business-rule checks remained important.

#### 24E. How did you determine appropriate retry limits?

**Project:** EA | Bounded execution

At EA, we implemented bounded retries and explicit failure states to prevent uncontrolled agent execution. The retry policy balanced recovery from transient errors against latency, cost, and repeated tool actions. Permanent failures, such as invalid permissions, required a different response from temporary failures. An exhausted retry budget led to a failure path instead of indefinite execution. The key was enforcing the limit in orchestration code rather than relying on the model.

*Practice configuration:* One initial attempt plus two retries for transient, safe-to-repeat failures, with exponential backoff and jitter. This is an illustrative configuration, not a client setting.

#### 24F. How did you measure effectiveness?

**Project:** EA | Evaluation harness

At EA, I developed the evaluation harness to assess retrieval and agent workflow behavior. Component-level evaluation helped isolate retrieval problems, tool execution failures, and invalid structured outputs. The harness also supported assessment of the overall investigation rather than relying on a single accuracy score. Relevant measures include task completion, tool success rate, schema pass rate, retrieval relevance, latency, and human review outcomes. I focus on explaining the evaluation method rather than disclosing internal measurements.

#### 24G. Would you make the same technical decisions today?

My starting point is the business requirements rather than the previous technology choices. I compare model capabilities, security controls, integration requirements, and evaluation results. I retain principles such as structured outputs, bounded execution, least privilege, and human oversight. Tools may change, but reliability and governance requirements remain.

#### 24H. Why hybrid search instead of vector search alone?

**Project:** Capital One

At Capital One, we used hybrid search because internal policy documents contained both semantic meaning and exact terminology. Vector retrieval helped find conceptually relevant documents, while keyword search supported policy references and specific identifiers. We applied reranking to refine the retrieved candidates and used metadata to constrain access and effective dates. This provided a stronger retrieval design than relying on semantic similarity alone.

#### 24I. Why patient-level validation instead of random row splitting?

**Project:** Medtronic

At Medtronic, we used patient-level validation because multiple records could belong to the same patient. Random row splitting could place one patient's records in both training and testing datasets, leading to overly optimistic performance estimates. We separated patients across the validation partitions to reduce that leakage risk. This gave us a more meaningful way to assess generalization to unseen patients.

#### 24J. Why compare gradient boosting with a deep learning model?

**Project:** Medtronic

At Medtronic, we compared gradient-boosted models with PyTorch sequence models for alert prioritization. Gradient boosting provided a strong baseline for structured temporal features, while the sequence model offered a way to learn temporal relationships. We considered predictive performance and calibration when evaluating the approaches. The comparison helped determine whether added model complexity was justified by the needs of the alert-ranking problem.

#### 24K. Why BERT instead of TF-IDF?

**Project:** Roblox

At Roblox, we used BERT for NLP-based content moderation because the meaning of potentially harmful language depended on context. TF-IDF represents text primarily through weighted word frequencies, while BERT learns contextual representations. That distinction mattered for slang and ambiguous language. BERT required more computational resources, so model quality, inference latency, and reviewer workload were important considerations.

## 5. Agile-based questions

The following Agile examples use a representative two-week Scrum practice case to demonstrate delivery knowledge. They describe a simulated team process, not an assertion about a particular client’s sprint calendar, estimation policy, or release procedures.

### 25. Walk me through the Agile process followed in your most recent project.

**Practice case:** AI delivery team

We began each iteration by refining the backlog, clarifying acceptance criteria, and identifying dependencies between retrieval, orchestration, and evaluation. I contributed technical estimates, implemented assigned work, and reviewed changes. During the sprint, I communicated blockers and tested AI behavior alongside conventional software functionality. We demonstrated completed features during the review and used the retrospective to improve our delivery process.

### 26. What Agile ceremonies did you participate in, and what was your contribution to each?

**Practice case:** Scrum ceremonies

I participated in sprint planning, daily stand-ups, backlog refinement, sprint reviews, and retrospectives. During planning, I assessed feasibility and dependencies. In stand-ups, I communicated progress, upcoming work, and blockers. During refinement, I clarified technical acceptance criteria. I demonstrated validated functionality in reviews and contributed improvement ideas in retrospectives. My focus was keeping engineering execution aligned with the team's goals.

| Activity | Engineering contribution |
| --- | --- |
| Sprint planning | Technical feasibility, capacity, estimates |
| Daily stand-up | Progress, next steps, impediments |
| Backlog refinement | Clarify requirements and dependencies |
| Sprint review | Demonstrate completed functionality |
| Retrospective | Identify process and quality improvements |

### 27. How long were your sprints, and how did your team determine sprint capacity?

**Practice case:** Sprint capacity

Our practice team used two-week sprints. We reviewed historical velocity, engineer availability, planned leave, and ongoing support responsibilities before deciding how much work to commit to. I accounted for experimentation and evaluation uncertainty in AI stories and reserved capacity for integration issues. This helped the team make realistic commitments instead of treating all available calendar time as development capacity.

### 28. How did your team estimate user stories? Did you use story points or hours?

**Practice case:** Story estimation

We estimated user stories using Fibonacci-style story points, based on relative effort, complexity, and uncertainty. I helped identify dependencies, integration requirements, and testing effort before the team agreed on an estimate. For unfamiliar AI tasks, we created a time-boxed research spike to reduce uncertainty before estimating implementation. We used hours when planning short, well-defined activities rather than converting points directly into hours.

### 29. How did you collaborate with the Product Owner, Scrum Master, and other stakeholders?

**Practice case:** Product and engineering collaboration

I collaborated with the Product Owner to clarify business priorities and acceptance criteria, and with the Scrum Master to address impediments. When a story depended on an external API or data source, I discussed constraints with the responsible engineers and communicated the delivery impact. I helped translate business requirements into achievable technical tasks while keeping stakeholders informed about risks and trade-offs.

### 30. What was your team's Definition of Ready and Definition of Done?

**Practice case:** Readiness and completion criteria

Our Definition of Ready required a clear objective, acceptance criteria, known dependencies, and a reasonably estimated scope. Our Definition of Done required completed implementation, code review, passing automated tests, and applicable documentation and security checks. For AI changes, we also required relevant evaluation gates for retrieval, structured outputs, and failure handling. This separated working code from a feature that was ready for release.

| Definition of Ready | Definition of Done |
| --- | --- |
| Clear business requirement | Implementation complete |
| Acceptance criteria defined | Code reviewed |
| Dependencies identified | Automated tests passed |
| Scope understood | Applicable AI evaluation gates passed |
| Work reasonably estimated | Security and documentation requirements satisfied |

### 31. How frequently did your team release features to production?

**Practice case:** Release management

We planned delivery in two-week increments, but production deployment depended on readiness rather than the sprint boundary. Before releasing a change, we completed integration tests, applicable AI regression evaluations, security checks, and the required approvals. I contributed implementation and evaluation evidence, while the responsible release team coordinated deployment. This kept release decisions focused on validated behavior instead of calendar commitments.

### 32. How did you communicate blockers and manage dependencies across teams?

**Practice case:** External API dependency

When an external API dependency blocked agent integration, I documented the issue in the work tracker, identified the owning team, and communicated the expected delivery impact during stand-up. I coordinated with the API owner to clarify the response contract and used mocked responses to continue testing unaffected components. Once the dependency was resolved, I ran integration tests to validate the actual API behavior.

## 6. Tricky leadership questions

### 33. Your strongest developer consistently delivers results but negatively impacts team morale. How would you handle it?

I address the behavioral issue privately while acknowledging the developer’s technical contributions. I provide specific examples, explain the impact on team morale, establish clear expectations, and monitor improvement. Individual productivity does not excuse behavior that reduces overall team effectiveness. Strong engineering teams require both technical capability and professional collaboration.

### 34. You discover a critical issue just before production release, but fixing it would delay an important business commitment. What would you do?

My first priority is assessing severity, affected functionality, and business or safety impact. I communicate the risk immediately and present options: delay the release, disable the affected feature, or deploy a safe subset. In financial services or healthcare, I do not recommend releasing functionality that creates unacceptable security or safety risk. The final decision must follow established governance requirements.

### 35. Your team performs exceptionally well when you are present but struggles whenever you are unavailable. What does this tell you about your leadership?

That indicates the team has become too dependent on my involvement. I address it through clearer documentation, delegated responsibilities, defined decision boundaries, and knowledge sharing. Effective leadership creates shared ownership and independent decision-making. My goal is to develop engineers who understand the implementation and the reasoning behind it, so the team can operate without constant supervision.

### 36. You inherit a team that has lost confidence in leadership. How would you rebuild trust?

I start by listening to team members individually and understanding what caused the loss of trust. I establish clear expectations, communicate decisions transparently, and focus on achievable improvements. I avoid making promises before understanding the situation. Trust is rebuilt through consistent follow-through, accountability, and demonstrated behavior rather than motivational conversations alone.

### 37. A high-performing developer refuses to mentor junior team members, arguing that it affects their productivity. How would you handle it?

I first identify whether the concern is workload, recognition, or lack of mentoring experience. I explain how knowledge sharing reduces dependency and improves long-term productivity, then allocate capacity for mentoring as part of the developer’s responsibilities. Pair programming, documentation, and scheduled technical sessions can make mentoring manageable without ignoring delivery commitments.

> Question 38 is absent from the original questionnaire.

### 39. A client repeatedly changes requirements but refuses to adjust the delivery timeline. How would you manage the situation?

I explain how each requirement change affects scope, complexity, dependencies, and delivery risk. I present realistic options: reduce existing scope, move lower-priority features to another release, adjust resources where practical, or revise the timeline. I document the agreed priorities and communicate their impact. Flexibility is important, but delivery commitments must remain realistic.

### 40. You discover a production issue caused by code you approved during a review. How would you take responsibility?

I take responsibility for approving the change and prioritize mitigation of production impact. I coordinate with the team to identify the root cause, implement a fix or rollback, and validate recovery. Afterward, I examine why the review and testing process missed the issue and strengthen the relevant safeguards. The objective is accountability and prevention, not blame.

### 41. Your team fails to deliver because of an external dependency. Would you still consider yourself accountable?

Yes. I may not control the external dependency, but I am accountable for identifying, communicating, and managing its risk. I keep stakeholders informed and explore alternatives such as mocks, phased delivery, or dependency isolation. Accountability means taking ownership of the response and communication even when the original cause is outside my control.

### 42. A colleague asks you to approve a pull request without reviewing it because of an urgent deadline. How would you respond?

I do not approve code that I have not adequately reviewed. Approval represents an engineering quality checkpoint. For an urgent deadline, I prioritize the review, involve another qualified reviewer, or reduce the scope of the change. Automated tests provide useful evidence, but they do not replace human judgment about security, architecture, and maintainability.

### 43. Tell me about a time when you had to unlearn something to become more effective.

Coming from traditional software engineering, I was accustomed to deterministic behavior for many functions. Generative AI introduced probabilistic behavior and additional uncertainty. I adapted my testing approach to include evaluation datasets, behavioral testing, structured validation, and failure handling. Traditional engineering principles still apply, but AI systems require additional methods to measure reliability.

### 44. What is a professional weakness that has previously benefited you but could become a problem in a leadership role?

I have a tendency to become deeply involved in technical problem-solving. That helps me understand architecture and identify issues, but it can become a leadership problem if I take over responsibilities that should belong to other engineers. I am working on balancing hands-on contributions with delegation, mentoring, and shared ownership. My goal is to develop the team rather than become its primary dependency.



### 45. Management asks you to reduce testing efforts to meet a release deadline. Where would you draw the line?

My boundary is critical release risk. I distinguish lower-risk testing activities from mandatory security, data integrity, core functionality, and compliance validation. I also protect critical AI evaluation gates. If the team cannot complete the necessary validation by the deadline, I recommend reducing feature scope or delaying the release rather than accepting an unacceptable risk.

## 7. Fundamental software engineering questions

Questions 46–56 are derived from the eleven technical areas specified in the original document. Practical AI applications are included alongside standard engineering concepts.

### 46. Explain REST APIs, HTTP methods, status codes, and authentication mechanisms.

**Application:** EA agent tool integration

At EA, our agentic system interacted with controlled game build APIs to retrieve investigation data. REST is an architectural style commonly implemented over HTTP. GET retrieves resources, POST submits data, PUT replaces a resource, PATCH partially updates it, and DELETE removes it. In that kind of integration, authentication, response codes, request validation, timeouts, and error handling are essential to reliable tool execution.

| Method | Typical purpose |
| --- | --- |
| GET | Retrieve a resource |
| POST | Submit data or create a resource |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Remove a resource |

| Status code | Meaning |
| --- | --- |
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Valid authentication credentials missing |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

**Follow-up:** Authentication verifies identity; authorization determines what an authenticated identity is permitted to access. Authentication mechanisms include API keys, OAuth 2.0 access tokens, and signed requests. The appropriate choice depends on the API and security architecture.

### 47. How do you test and debug APIs using Postman?

I use API testing tools such as Postman to isolate backend behavior from application logic. I configure the endpoint, method, headers, authentication, and request body. Then I inspect the status code, response payload, headers, and response time. I test successful requests as well as invalid input, missing permissions, and other failure conditions to identify where the issue originates.

### 48. Explain Git, branching, merging, and conflict resolution.

**Application:** Software engineering and personal development workflow

I use Git for version control and collaborative development. My typical workflow involves creating a feature branch, implementing changes, committing incrementally, and submitting a pull request. When conflicts occur, I review both changes and resolve them according to intended behavior. Automated checks and code review should pass before merging. This maintains quality and traceability.

```mermaid
flowchart LR
    A[Create feature branch] --> B[Implement and commit]
    B --> C[Run tests]
    C --> D[Open pull request]
    D --> E[Automated checks and review]
    E --> F[Merge]
```

### 49. How do you use AI-powered coding assistants and validate AI-generated code?

I use AI coding assistants to accelerate development, understand unfamiliar code, generate tests, and explore alternatives. However, I treat generated code as an unverified contribution. I review its logic, dependencies, security implications, and architectural compatibility. I execute automated tests and validate behavior. The engineer remains responsible for the implementation regardless of how the code was generated.

**Risks:** Hallucinated APIs, insecure code, incorrect logic, unnecessary dependencies, outdated patterns, and sensitive data exposure.

### 50. Explain the Software Development Life Cycle (SDLC).

The SDLC is the process of delivering and maintaining software. It includes requirements gathering, design, implementation, testing, deployment, and maintenance. In AI engineering, I extend this process to data preparation, model selection, experimentation, evaluation, and governance. Production monitoring and feedback help identify performance issues and improvements. The goal is quality throughout the entire lifecycle.

```mermaid
flowchart LR
    A[Requirements] --> B[Design]
    B --> C[Development]
    C --> D[Testing and evaluation]
    D --> E[Deployment]
    E --> F[Maintenance and monitoring]
    F --> A
```

### 51. Explain CI/CD and deployment processes.

**Application:** Software engineering, Git-based workflows, and Jenkins

In my software engineering roles, I worked with CI/CD workflows using tools including Jenkins and Git-based development. Continuous Integration validated changes through builds, tests, and quality checks. Continuous Delivery prepared validated changes for release, while Continuous Deployment automatically releases qualifying changes. For AI systems, I also recognized the need for prompt regression testing, structured output validation, and evaluation gates before deployment.

```mermaid
flowchart TD
    A[Code change] --> B[Build, lint, unit tests]
    B --> C[Integration tests and AI evaluation]
    C --> D[Security checks and release gates]
    D --> E[Deployment]
    E --> F[Monitoring and rollback readiness]
```

### 52. How do you approach debugging, troubleshooting, logging, and monitoring?

**Application:** EA agent observability

At EA, the multi-agent QA system needed visibility into agent execution, retrieved evidence, tool results, and failures. Our design included audit traces and explicit failure states. I used the evaluation work to help isolate problems within retrieval and orchestration. Structured logs, metrics, and correlation identifiers are useful for connecting events across components while avoiding unnecessary exposure of sensitive data.

| Observability concept | Purpose | AI example |
| --- | --- | --- |
| Logs | Record events | Tool execution failed |
| Metrics | Quantify behavior | Tool failure rate |
| Traces | Follow execution across services | Agent investigation workflow |
| Alerts | Notify about significant conditions | Failure rate above threshold |

### 53. Explain unit testing, integration testing, and code coverage.

**Application:** EA evaluation harness

At EA, I contributed to the evaluation harness for the AI workflow. Unit tests verify individual functions, integration tests validate interactions such as retrieval and orchestration, and end-to-end tests exercise the complete workflow. Code coverage measures how much code is exercised, not how effective assertions are. AI evaluation complements traditional tests by measuring retrieval quality, structured outputs, and agent behavior.

| Testing level | Example |
| --- | --- |
| Unit | Validate a JSON Schema or retry policy |
| Integration | Test retrieval and orchestration together |
| End-to-end | Complete a simulated QA investigation |
| AI evaluation | Measure groundedness, retrieval quality, or task completion |

### 54. What do you look for during code reviews, and how do you maintain coding standards?

I evaluate correctness, readability, maintainability, security, and architectural consistency. I review error handling, edge cases, and test coverage. For AI systems, I also examine prompt construction, permissions, structured outputs, retry behavior, and sensitive data handling. I provide actionable feedback based on engineering reasoning and rely on agreed standards and automated checks for consistency.

### 55. Explain basic software security principles and best practices.

**Application:** Capital One and EA governance

At Capital One, our RAG design used document access metadata, evidence-based responses, and auditability. At EA, the agent architecture included scoped tool access, IAM permissions, structured validation, and human review. These designs applied principles of least privilege and controlled execution. In AI systems, authorization and security must be enforced by the application or infrastructure, rather than depending entirely on the model to follow instructions.

| Principle | AI engineering application |
| --- | --- |
| Least privilege | Scoped IAM permissions and tool access |
| Authentication | Verify caller identity |
| Authorization | Enforce document and tool permissions |
| Input validation | Schema and business-rule validation |
| Encryption | Protect data in transit and at rest |
| Secret management | Avoid hardcoded credentials |
| Human oversight | Approval for appropriate high-risk actions |
| Auditing | Record important system decisions securely |

### 56. What design patterns and software engineering principles have you used?

At EA, I applied separation of concerns through the multi-agent architecture, separating orchestration, retrieval, tool execution, and evaluation. That made individual responsibilities easier to understand and test. My software engineering background also included modular architectures such as MVVM and MVVM-C. Patterns such as adapters and dependency injection can further reduce coupling and improve testability when integrating external services.

| Pattern or principle | Purpose | AI engineering example |
| --- | --- | --- |
| Orchestrator-worker | Coordinate specialized components | Multi-agent investigation |
| Strategy | Interchange implementations | Retrieval strategies |
| Adapter | Standardize incompatible interfaces | Model providers and external tools |
| Factory | Create suitable implementations | Model client selection |
| Observer | Respond to events | Monitoring notifications |
| Repository | Abstract data access | Vector store interface |
| Dependency injection | Supply dependencies externally | Substitute a mock LLM client |
| Circuit breaker | Temporarily stop calls to failing services | Unavailable model provider |

The table gives practical examples of patterns to discuss, not a claim that every pattern was implemented in every project.

## 8. Additional technical follow-ups

| Question | Concise answer |
| --- | --- |
| What is idempotency? | Repeating an operation has the same intended effect as performing it once. |
| What is a race condition? | Correctness incorrectly depends on the timing of concurrent operations. |
| What is asynchronous programming? | Executing work without unnecessarily blocking while waiting for operations to complete. |
| What is a memory leak? | Memory remains allocated even though the application no longer needs it. |
| What is tight coupling? | Components depend heavily on each other's implementation details. |
| What is technical debt? | Future maintenance costs created by earlier technical compromises. |
| What is regression testing? | Verifying that changes have not broken existing behavior. |
| What is exponential backoff? | Increasing the delay between retries, typically multiplicatively. |
| What is horizontal scaling? | Adding more instances of an application or service. |
| What is vertical scaling? | Increasing the resources of an existing instance. |
| What is a rollback? | Restoring a previous known-good version or configuration. |
| What is an API contract? | An agreement defining requests, responses, and expected behavior between systems. |
| What is data leakage? | Information unavailable at real-world prediction time improperly influences training or validation. |
| What is a mock? | A test substitute that simulates a dependency and can verify interactions. |
| What is a bottleneck? | A component that limits overall system performance or throughput. |
