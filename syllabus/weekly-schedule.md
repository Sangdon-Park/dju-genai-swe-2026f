# Detailed Weekly Schedule

This schedule expands the 15-week outline for **Generative AI Software Engineering (406323-01)**. Each regular class meets in one three-hour block that combines concept instruction and hands-on work.

## Week 1 — Course Orientation and Software Engineering in the Generative AI Era

Students review the course goals, assessment structure, laboratory workflow, and AI usage policy. The class maps generative AI capabilities and limitations to the software development life cycle while emphasizing human responsibility for verification. Students prepare an individual Google account, obtain a Gemini API key, and check their development setup.

**Tools:** Google AI Studio, Gemini API, Python

## Week 2 — How Large Language Models Work and Code-Specialized Models

The class introduces tokens, context, next-token prediction, and the characteristics of code-specialized models. Students examine trade-offs among model capability, latency, context limits, and cost. A controlled API experiment compares outputs under different decoding parameters.

**Tools:** Gemini API, Python

## Week 3 — Prompt Engineering and Context Design

Students design prompts with explicit roles, goals, constraints, examples, and output schemas. They compare multiple prompts and context packages for the same task. Results are evaluated for consistency, correctness, structure, and token use.

**Tools:** Gemini API, Python, JSON

## Week 4 — Requirements Engineering with Generative AI

Students use a model to extract functional requirements, non-functional requirements, constraints, ambiguities, and omissions from stakeholder narratives. They review the generated items against the source rather than accepting them as authoritative. The final artifact is revised to be traceable and testable.

**Tools:** Gemini API, requirements templates

## Week 5 — AI-Assisted Software Design and Architecture

Students generate components, responsibilities, interfaces, and data-flow descriptions from a requirements set. They ask the model for alternative designs and compare the trade-offs against stated quality attributes and constraints. The exercise focuses on detecting omissions and inconsistencies in generated design artifacts.

**Tools:** Gemini API, Markdown design artifacts

## Week 6 — AI Pair Programming and Coding Agents

Students give Cline a bounded implementation task that requires coordinated changes across multiple files. They inspect the proposed plan, diffs, and commands before approving each step. The laboratory highlights clear task framing, incremental changes, and human review of agent actions.

**Tools:** VS Code, Cline, Gemini API, Git

## Week 7 — AI-Assisted Code Review and Refactoring

Students prompt a model to identify defect candidates, duplication, readability problems, and maintainability risks. They verify each review comment against the code and distinguish useful findings from false positives. Small behavior-preserving refactorings are validated with tests.

**Tools:** Gemini API, Git, project test runner

## Week 8 — Midterm Examination

Students complete the midterm examination under no-AI conditions. The examination assesses the concepts and practical reasoning developed in Weeks 1–7. No cloud service is used during the examination.

**Tools:** None

## Week 9 — Automated Test Generation with Generative AI

Students derive normal, boundary, and error cases from requirements and source code. They generate unit tests and run them rather than judging them only by appearance. Coverage data and failure results guide the removal of redundant tests and the addition of missing cases.

**Tools:** Gemini API, Python test runner, coverage tools

## Week 10 — AI-Assisted Debugging and Automated Program Repair

Students use failure symptoms, logs, and test output to propose fault locations and competing cause hypotheses. They generate a minimal patch and inspect it for unsupported changes. Regression tests determine whether the proposed repair is correct and whether it introduces side effects.

**Tools:** Gemini API, debugger, project test runner, Git

## Week 11 — Retrieval-Augmented Generation over Codebases

Students divide a codebase into retrievable units, generate embeddings, and retrieve context relevant to a development question. Retrieved evidence is supplied to the model so that answers can be checked against the repository. Students measure retrieval quality, embedding volume, and cost; the workload requires high-volume Vertex AI Embeddings calls beyond the course's free-tier path.

**Tools:** Vertex AI Embeddings, Vertex AI Gemini models, Python

## Week 12 — Software Agents and Automated Workflows

Students assemble an agent loop that plans, invokes tools, observes results, and revises its next action. A single task may generate dozens of model calls, so students record call counts, cost, completion criteria, and failure recovery. OpenCode is examined as a reference implementation, and human approval points are kept explicit.

**Tools:** Vertex AI Gemini models, OpenCode, Git, project test runner

## Week 13 — Security, Licensing, and Ethics of Generative AI

Students examine prompt injection, sensitive-data exposure, and insecure generated code through controlled demonstrations. They apply licensing, copyright, attribution, and academic-integrity principles to development scenarios. The class concludes by matching identified risks to concrete mitigations and documentation practices.

**Tools:** Gemini API, controlled prompt-injection examples

## Week 14 — Team Project Presentations and Demonstrations

Teams present and demonstrate software created with an AI-assisted development process. Each team explains its requirements, design, implementation, tests, revisions, AI usage record, and verification evidence. Vertex AI supports the final iterative project workload, and teams report their usage and cost observations.

**Tools:** Vertex AI Gemini models, Vertex AI Embeddings as applicable, Cloud Storage

## Week 15 — Final Examination

Students complete the final examination under no-AI conditions. The examination assesses the concepts and practical reasoning developed across the semester, with emphasis on Weeks 9–14. No cloud service is used during the examination.

**Tools:** None
