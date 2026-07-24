# Generative AI Software Engineering

**Daejeon University** · Department of Computer Engineering · Fall 2026
<!-- TODO: Confirm the official English department name. Temporary wording: Department of Computer Engineering. -->
<!-- TODO: Confirm the official semester wording. Temporary wording: Fall 2026 (2026-2 semester); assumed start date: 2026-09-01. -->

| | |
|---|---|
| **Course Code** | 406323-01 |
| **Instructor** | **Sangdon Park** (박상돈) · sangdonpark@dju.kr |
| **Credits** | 3 credits / 3 contact hours |
| **Schedule** | Saturday, periods 5–7 (3-hour block) |
| **Location** | Convergence Science Building (Bldg. 24), Room 24405 |
| **Enrollment** | approx. 30 students |
| **Language** | Korean (course materials include English technical sources) |
| **Institution** | [Daejeon University](https://www.dju.ac.kr), Daejeon, South Korea |

<!-- TODO: Confirm expected enrollment. Temporary wording: approx. 30 students. -->

## Course Description

This undergraduate software engineering course examines how large language models can be integrated across requirements analysis, design, implementation, testing, and maintenance. Each three-hour weekly block combines concept instruction with hands-on laboratory work. During the latter part of the semester, student teams plan, implement, and present software using an AI-assisted development process. The course emphasizes an engineering mindset in which generated artifacts are critically verified, measured, and improved rather than accepted without review.

## Learning Objectives

1. Students will be able to explain the opportunities and limitations of generative AI at each stage of the software development life cycle.
2. Students will be able to explain how large language models operate, account for cost and context constraints, and select suitable models and decoding parameters.
3. Students will be able to use structured prompts to produce requirements specifications, design artifacts, code, and tests.
4. Students will be able to verify the correctness, security, and maintainability of AI-generated code through review, testing, and static analysis.
5. Students will be able to implement tools that use retrieval-augmented generation and agent techniques to solve problems at real-codebase scale.
6. Students will be able to identify security threats, licensing and copyright concerns, and academic-integrity issues and respond responsibly.

## Weekly Schedule

| Week | Topic | Cloud Usage |
|---:|---|---|
| 1 | Course Orientation and Software Engineering in the Generative AI Era | Account and API key setup |
| 2 | How Large Language Models Work and Code-Specialized Models | Gemini API — decoding parameter experiments |
| 3 | Prompt Engineering and Context Design | Gemini API — structured output, prompt comparison |
| 4 | Requirements Engineering with Generative AI | Gemini API — requirements extraction |
| 5 | AI-Assisted Software Design and Architecture | Gemini API — design artifact generation |
| 6 | AI Pair Programming and Coding Agents | Gemini API via Cline — multi-file editing |
| 7 | AI-Assisted Code Review and Refactoring | Gemini API — review and refactoring |
| 8 | Midterm Examination | — |
| 9 | Automated Test Generation with Generative AI | Gemini API — test generation, coverage analysis |
| 10 | AI-Assisted Debugging and Automated Program Repair | Gemini API — fault localization, patch generation |
| 11 | Retrieval-Augmented Generation over Codebases | **Vertex AI Embeddings — high volume; free tier insufficient** |
| 12 | Software Agents and Automated Workflows | **Vertex AI — agent loops, dozens of calls per task** |
| 13 | Security, Licensing, and Ethics of Generative AI | Gemini API — prompt injection demonstrations |
| 14 | Team Project Presentations and Demonstrations | **Vertex AI — team project workloads** |
| 15 | Final Examination | — |

See the [detailed weekly schedule](syllabus/weekly-schedule.md) for weekly descriptions and tools.

## Assessment

| Component | Weight |
|---|---:|
| Attendance | 10% |
| Midterm Examination | 25% |
| Assignments | 20% |
| Final Examination | 30% |
| Team Project | 15% |

## Cloud Resources and Infrastructure

Every student obtains a Gemini API key with an individual Google account and uses it in weekly laboratory work. For this course, free-tier work is limited to Flash-family models; its quotas are not sufficient for the high-volume work in the following parts of the course:

- **Week 11 (RAG):** generating embeddings for a codebase requires a large number of embedding API calls.
- **Week 12 (Agents):** a single agent-loop run can require dozens of model calls.
- **Weeks 11–14 team project:** teams repeatedly generate, test, diagnose, and revise code.

During these periods, Google Cloud teaching credits will support access to higher-capability models through Vertex AI. The course uses **Vertex AI (Gemini models)**, **Vertex AI Embeddings**, and **Cloud Storage** for project artifacts. Students also configure budget alerts and monitor their own usage as part of the laboratory work.

*Cloud cost awareness — measuring token consumption, setting budget alerts, and choosing the cheapest model that meets a quality bar — is treated as an explicit engineering skill in this course.*

## Development Environment

- Python 3.11+
- Git / GitHub
- VS Code
- Cline (VS Code extension)
- Google AI Studio / Vertex AI
- OpenCode (Week 12 reference implementation)

## Repository Contents

- [Syllabus](syllabus/) — Korean course plan and detailed English weekly schedule
- [Setup guides](setup/) — environment, Gemini API key, Cline, and cloud-credit setup
- [AI usage policy](policy/ai-usage-policy.md) — responsible-use and academic-integrity rules

## Contact

Sangdon Park — sangdonpark@dju.kr · Department of Computer Engineering, Daejeon University
