# FinPath AI — Written Submissions

---

## Written problem and solution statement

Millions of people make important financial decisions without personalized guidance. Someone may want to pay down debt, build savings, or plan for a major goal, but most calculators only address one part of their situation. General purpose chatbots can also provide financial numbers that sound convincing but may be inaccurate because they estimate or round without verification.

FinPath AI was created to address this problem. It is a personal finance copilot built with IBM watsonx Orchestrate. Its purpose is to provide personalized financial reasoning that users can verify and understand.

The system follows one strict rule: every number in an answer must come from a verified calculation tool. If a calculation has not been performed by a tool, the number cannot appear in the response. After each response, the application compares the financial figures in the answer with the original calculation output. If a value differs by more than fifty cents, the application displays a warning. If the numbers match, the user sees a verification badge.

A user begins by entering information about income, expenses, savings, debt, and their main financial goal. The application immediately calculates a financial health score from 0 to 100 based on cash flow, emergency fund coverage, debt to income ratio, and savings rate.

The user can then ask questions such as, "Can I invest 300 dollars each month while maintaining three months of emergency savings?" The agent uses the user's actual financial profile to compare strategies, calculate projected savings, analyze monthly cash flow, and perform a stress test. The user can also ask follow up questions, such as what would happen if their income decreased by 10 percent. The system compares the new results with the previous results.

A second specialist agent answers educational questions about topics such as emergency funds, compound interest, debt repayment, and savings rates. It retrieves information from a verified knowledge base and includes citations with its answers.

FinPath AI uses only synthetic data and does not recommend specific financial products or investments. It also includes a demo mode so the application remains functional if the AI agent is temporarily unavailable. Every response ends by reminding users that the information is educational and not financial advice.

FinPath AI directly improves personal financial productivity. What previously required hours of manual spreadsheet work — building a debt payoff schedule, stress testing a budget against an income drop, comparing two savings strategies side by side — now takes a single five-minute conversational session. A user enters their numbers once and can ask unlimited follow-up questions in the same thread, with the agent always comparing the new result against the previous one. There is no context switching between tools, no formula maintenance, and no risk of a miscalculation going unnoticed. The verification badge confirms every figure after each response, so users can act on the results with confidence instead of spending additional time double-checking them.

---

## Written statement on technology

IBM Bob was the primary development environment for FinPath AI. I used Bob in Agent mode throughout the project to develop features, identify bugs, improve the interface, and document the system.

One important issue Bob helped identify was a silent interest rate error. When a user entered an interest rate as 20 instead of 0.20, the application interpreted it as a 2000 percent annual rate without displaying a warning. Bob helped add input validation and created regression tests for this issue. These changes increased the total test count from 193 to 217.

Bob also helped create the system architecture documentation, including a diagram showing how information moves from the user interface to the watsonx Orchestrate agent, then to the calculation tools, and finally back to the user. It was also used to improve the landing page, the step by step financial profile wizard, and the results panel. Bob supported the documentation for responsible AI, data sources, deployment, and project changes.

Bob's contribution to the project was itself a productivity demonstration. Each session started with a plain-English instruction. Bob investigated the codebase, proposed the minimal change, applied it, and ran the tests without leaving the editor. The rate-validation bug fix, which could have taken hours to track down manually, was identified, patched, and regression-tested in a single Bob session. Using Bob in Agent mode throughout the project meant features were delivered faster, with fewer manual steps, and with test coverage verified at every stage.

IBM watsonx Orchestrate provides the agent runtime for FinPath AI. The main agent uses a ReAct reasoning process. Its instructions require it to use a verified calculation tool for every number, reproduce tool results accurately, state its assumptions, compare previous and updated results, and include the educational disclaimer.

Twelve calculation tools are connected to the platform. They support cash flow analysis, debt payoff calculations, savings growth, scenario comparison, stress testing, emergency fund analysis, goal planning, and multi debt strategies. The tools receive the user's exact inputs and return the calculated results.

A second agent answers conceptual financial questions. It retrieves cited information from a knowledge base containing four personal finance explainers. It does not perform calculations.

Conversation continuity is maintained by watsonx Orchestrate through server side threads. If the agent is unavailable, the application automatically switches to demo mode so users can still explore the health score and financial projections.
