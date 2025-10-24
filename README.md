# LangGraph

### What/why/where use is LangGraph?
- LangGraph is an advanced version of LangChain where your LLM based RAG app work beyond cimple `chain` concept. Like LangGraph is a useful when the organization wants scalable agent where actions really matters (like task exection capabilty with accessing tools), LangGraph workflow is like nodes represents the steps of the tasks and edges represents the flow between them.

## Key Characteristics

### Autonomous

- Autonomy is like making decisions and take actions by itself to achieve a goal, without needing step-by-step human instructions.

1. Example, AI Recruiter is autonoums
2. It's Proactive
3. Autonomy in multiple facts
   a. Execution
   b. Decision making
   c. Tool Usage
4. Autonomy can be controlled
   a. Permission Scope - Limit what tools or actions the agent can perform independetly. (Can screen candidates, but needs approval before rejecting anyone.)
   b. Human-in-the-Loop(HITL) - insert checkpoints where human approval is required before continuing. (Can I post this JD (Job Description.))
   c. Guardrails / Policies - Define hard rules or ethical boundaries the agent must follow. (Never schedule interviews or weekends)
5. Autonomy can be dangerous (Control is essential)
   a. The app auto sends out job offers with incorrect saleirs or terms.
   b. The app shortlists candidates by age or nationality, violating anti-discrimination laws.
   c. The app spending extra on tools.

---

### Goal Oriented

- Goal-Oriented means AI system operates with a persistent (core goal) objective in mind and continuously directs its actions to achieve that obj, rather than just responding to isolated prompts.

1. Goal acts as a compass for autonomy
2. Goals can come with constraints (like hire a backend engineer then what are the constraints like how much experience required, skills needed, remote/on-site work mode, education etc.)
3. Goals are stored in core memory
4. Goals can be altered

---

### Planning

- Planning is the crucial part where the high-level goal divide into a structured sequence of actions or sub task / subgoals and decide the best path to achieve the goal, its like looping structure planning -> Executing -> Repeat.
- Step 1: Generating multiple candidate plans
  **Plan A: Post JD on Likedin, Github Jonbs, Nokri etc.**
  **Plan B: Use internal referrals and hiring agencies.**
- Step 2: Evaluate each plan
  **Efficiency (Which is faster?).**
  **Tool Availabilty (Which tools are available?).**
  **Cost (Does it require premium tools?).**
  **Risk (Will it fail if we get no result?).**
  **Allignment with constraints (Remote-only? Budget?).**
- Step 3: Select the best plan with the help of:
  **Human-in-the-loop input (e.g., Which of these options do you prefer).**
  **A pre-prograamed policy (e.g., Favor low-cost channels first).**

---

### Reasoning

- Reasoning is the process which an agentic ai system interprets information, draws conclusions, make decisions. Both while planning ahead and while executing in real time.

- Reasoning During Planning
  1. Goal decomposition - Break down abstract goals into concrete steps
  2. Tools selection - Decide which tools will be needed for which steps
  3. Resource estimation - Estimate time, dependencies, risks

- Reasoning During Execution
  1. Decision-making - Choosing between options (e.g., 3 candidates match -> schedule 2 best, reject 1)
  2. HITL handling - Knowing when to pause and ask for help (Unsure about salary range)
  3. Error handling - Interpreting tool/API failures and recovering

  ### Adaptability

  - Adaptibility is showing the quick decision taking ability in certain conditions like to modify plans, strategies or actions in response to unexpected conditions - all while staying aligned with the goal.
1. Failures: Like in tools (e.g., API's)
2. External feedback (e.g., less no if applications)
3. Changing goals (Hiring freelancer)

---

### Context Awareness

- Context awareness is the agent's ability to understand, retain and utilize relevant information from the ongoing task, past interactions, user preferences and environmental cues to make better decisions throughout a multi-step process.
1. Types of context
   a. The original goal
   b. Progress till now + Interaction history
   c. Environment state
   d. Tool responses
   e. user specific prefrences
   f. Policy or Guardrails
2. Context awareness is implemented through memory
3. Short term memory
4. Long term memory

---

## Components

### Brain (LLM)

1. Goal Interpretation - Understands user instructions and translates them into objectives.
2. Planning - Breaks down high-level goals into subgoals and ordered steps.
3. Reasoning - Makes decisions, resolves ambiguity and evaluates trade-offs.
4. Tool Selection - Chooses which tool(s) to use at a given step.
5. Communication - Generates natural language outputs for humans or other agents

### Orchestrator (Manager in the company)

1. Task Sequencing - Determines the order of actions (step 1 -> step 2 -> ...).
2. Conditional Routing - Directs flow based on context (e.g., if failure, retry or escalate).
3. Retry Logic - Handles failed tool calls or reasoning attempts with backoff.
4. Looping & Iteration - Repeats steps (e.g., keep checking job apps until 10 are received).
5. Delegation - Decides whether to hand off work to tools, LLM or human.

### Tools

1. External Actions - Perform API calls (e.g., post a job, send an email, trigger onboarding, book tickets).
2. Knowledge Base Access - Retrieve factual or domain-specific information using RAG or search tools to ground responses.

## Supervisor

1. Approval Requests (HITL) - Agent checks with human before high-risk tasks (e.g., sending offers, buying subsrciption, spending money).
2. Guardrails Enforcement - Blocks unsafe or non-compliant behaviour.
3. Edge Case Escalation - Alerts humans when uncertainity / conflicts arises. (e.g., Which one / both to select, one have IIT / MIT degree but second have strong resume like experience, skills, projects, open-source contribution etc.).
