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

---

### Why / What LangGraph exists?

- Ans: LangGraph is the framework that enables stateful, multi-step & event-driven workflow using LLMs. It's ideal for designing single-agent and multi-agent agentic AI applications. Think of LangGraph as a flowchart engine for LLMs, you define steps (nodes), how they're connected (edges), and the logic that governs the transitions. LangGraph takes care of state management, conditional branching, looping, pausing/resuming and faulting features essential for building robust production grade AI systems.

### When to use what?

- Ans: Use LangChain when you're building simple, linear workflows like a prompt chain, summarizer or a basic retrieval system. Use LangGraph when your use case involves complex, non-linear workflows that need: Conditional paths, Loops, Human-in-the-loop steps, Multi-agent coordination, Asynchronous or event-driven execution.

### LangGraph vs LangChain ()

- Ans: LangChain is sequencial means go left -> right and does not pause until getting response but LangGraph is event driven means changes behaviour as per the special events like used in such tasks where your agent pause it self for monitor the activity. LangChain is state-less but LangGraph is statefull. 
- LangGraph provides fault tolerance facility to resume your tasks in case of small(like API's not working then retry logic triggered etc) or big problems (like system crash, server down etc.) means because LangGraph is statefull so it last state stored saved in persistent layer so eventually task will resume where it stopped.
- LangGraph provides human in the loop feature so eventually your agent wil be pause for some long time if human intervention needed then continue where from that point because of the edges provide interconnected nodes so you can achieve this think of it like you played a game up to 2 levels and you resume tommorrow from 3rd level but LangChain doesn't have this mechanism unless you've add by manually like breaking chain concept but still not ideal and so much messy and glue code and tough to manage.
- LangGraph supports nested workflows (subgraph concept work based on encapsulation) where you can connect the workflow one graph into another grapth so yes you can create multi agent system and best example is self driving cars like one collect sensor data secnd agent monitor the path third monitor the destination route like many more and one is the main like ceo or boss who overwatch / monitor on them. Observability is the main & core concept where you can moniotor, debug and understand what workflow is doing at runtime so this thing you can do with LangSmith and it's titly stik with LangGraph not like LangChain because it only understand the core thing like LLM, prompt and parsers etc., but not the glue code you written suppose you implement agent in your producution and so many users use it but suddenly you see that your agent behave differently and spends so much for accesing particular tool for finshing the task so in that case with LangSmith is really helpfull during auditing for checking why this happened like every detail what prompt user ask how agent behave, what's intutuion behind, what task is doing, which node he stops, where it stucked like eveything LangSmith note down.

### Should we still use LangChain?
- Ans: Yes, LangGraph is built on top of the LangChain it doesn't replace it becuase still you need to interact with LLM, chat prompt template, retrievers, document loaders, tools etc., without them building complex systems is not possible. So remember LangGraph handles orchastration while LangChain provides the buidling blocks for each step in that workflow.

---

# Params for starting with LangGraph

1. StateGraph: Choose as a main class in langgraph define every state you're needed with proper data validation.
2. add_node: for creating nodes in langgraph
``` python
graph.add_node('function_name', function_name)
```
3. add_edge: for creating edges (define flow or connectors between nodes) in langgraph
``` python
graph.add_edge(START, 'first_function_name', 'another_function_name', END)
```

---

# Chains

### Sequencial Chains
- Ans: These chains are executes tasks sequencially not dividing into groups. (i.e START -> task1 -> task2 -> ... -> taskn -> END)

### Parrarel Chains
- Ans: These chains execute same task with different answers. (i.e START -> based batsman score -> cal run rate -> total six & fours -> 50's -> 100's -> whole summary -> END)

### Conditional Chains
- Ans: These chains are called validators that executes task if condition valid otherwise follow another condition and complete the task. (i.e START -> student_score -> assigned rank like 1,2,3...n based on performance -> END)

---
# Persistance
- Ans: Persistance helps to save state (workflow) of the langgraph over period time.

### How persistance help?
- Ans: LangGraph doesn't have default settings to save each workflow data so whenver our workflow stuck at specific node we can't able to resume from that point but persistance help us, it saves each of the state's progress as a number of thread_1,2...n.

### Where persistance usefull?
- Ans: 1. Short Term Memory, 2. Fault Tolerence, 3. HITL, 4. Time Travel

---

# Streaming
- Ans: Streaming is a generator and nothing but giving writing effect during generating ans by LLM. It is beneficial for user experience with app feels alive rather than generating whole context(ans) at a time.

### How to use Streaming in LangGraph
- Ans: Rather than ```invoke()``` we use ```streaming()```.

---

# Observability

- Observability is essential for AI agents it gives evidence that how AI agent is actually working, so it creates UI observability loop around agent. It help us to trace each part of our agent cycle, so basically it helps in a two way, like if you're developer then you can trace and diagnose any faulty part and fix at that time and same for the production too.

**Applications**

- LangFuse: Truly free and best for dynamic prompt routing and evaluation support

- LiteLLM (AI app requests <- -> LiteLLM hosted server -> <- AI provider): Truly free and best for dynamic fallback model routing, budgeting, cost monitoring, and broad developer supporting features

- Langsmith: Similar to LangFuse but it's paid.

---

# Tools

Tools are basic functions but very useful for AI agents as without tools AI agents are like without hands they can assist but can't execute tasks by themselves.

There are two types of tools supported in LangGraph,and any agent architecture follow the same,

1. Built-in tools: LangGraph community driven pre-built tools for common use cases.

2. Custom tools: Here individual developer can create tools for specific use cases. We use @tool decorator for custom tools on top of functions.


Q. What tools can contain?

- Just like normal function it contains the main logic and information about the function / tools in docstrings, here it helps to LLM before accessing tool like about the tool, where to execute, what does this tool give.


- In LangGraph, a ToolNode is a prebuilt node type that acts as a bridge between your graph and external tools (functions, API's, utilities).

- Normally in LangGraph you write a node function yourself, it takes in state and returns a state.

- A `ToolNode` is a ready-made node which knows how to handle a list of LangChain tools.

- It's job is to listen for tool calls from LLM and automatically route request to correct tool then pass the tool's output back to the graph.

- Also we use `tools_condition` node which can decide whether require tool call or not.

---

# MCP

- Anthropic released MCP (Model Context Protocol) in 2019 to solve N*M problem. before MCP every app needed custom tool (slack / GitHub / Gmail or any other). MCP gives standard protocol or USB-C plug to connect agent with an MCP server where listed every tools. So any MCP compatible agent discover them and call them.

- So MCP is open standard protocol to connect agents to tools and data. Servers exposes tools and any MCP client can discover and call them. Which avoids custom integrations for each system.

- It has two main components

1. MCP Client: This is agent who sends requests to MCP server.

2. MCP Server: This is where we store all business logic form of tools there. We can create MCP server with help of `fastmcp` library.

- So MCP client sends request to MCP server and server gives relevant output and sends back to MCP client.


***Practical example of MCP Server and MCP Client with LangGraph***


1. MCP Server

```python

from mcp.server.fastmcp import FastMCP

mcp = FastMCP("MathTools")


@mcp.tool()
def add(a: float, b: float) -> float:
    """Add two numbers together."""
    return a + b


@mcp.tool()
def multiply(a: float, b: float) -> float:
    """Multiply two numbers together."""
    return a * b


if __name__ == "__main__":
    mcp.run(transport="stdio")

```


2. MCP Client (LangGraph)

```python
import asyncio
from typing import Annotated, TypedDict

from langchain_core.messages import BaseMessage, HumanMessage
from langchain_mcp_adapters.client import MultiServerMCPClient
from langchain_openai import ChatOpenAI
from langgraph.graph import END, START, StateGraph
from langgraph.graph.message import add_messages
from langgraph.prebuilt import ToolNode, tools_condition


class AgentState(TypedDict):
    messages: Annotated[list[BaseMessage], add_messages]


async def main() -> None:
    client = MultiServerMCPClient(
        {
            "math": {
                "command": "python",
                "args": ["math_server.py"],
                "transport": "stdio",
            }
        }
    )

    tools = await client.get_tools()
    llm = ChatOpenAI(model="gpt-4o-mini").bind_tools(tools)

    async def call_model(state: AgentState) -> dict:
        response = await llm.ainvoke(state["messages"])
        return {"messages": [response]}

    builder = StateGraph(AgentState)
    builder.add_node("llm", call_model)
    builder.add_node("tools", ToolNode(tools))

    builder.add_edge(START, "llm")
    builder.add_conditional_edges("llm", tools_condition)
    builder.add_edge("tools", "llm")

    graph = builder.compile()

    result = await graph.ainvoke(
        {"messages": [HumanMessage(content="What is (12 + 8) * 3?")]}
    )
    print(result["messages"][-1].content)


if __name__ == "__main__":
    asyncio.run(main())
```


Q. Why MCP + LangGraph?

Ans: You write tool once and reuse it across LangGraph or any MCP client while LangGraph gives you graph control, loops and check pointers.


Q. Why `stdio`?

Ans: If we setup MCP server local then we should use stdio and Streamable HTTP for remote or shared servers.


Q. Why `MultiServerMCPClient`?

Ans: It help us to add multiple MCP's and it's tools from separate services and turn them into one graph.

---

# HITL

HITL (Human In The Loop) designed approach in AI systems where humans are actively participates as check pointers for critical decision making like payment making, output review/edit pattern, ambiguity classification pattern and escalation pattern.

Q. Why HITL Exists?

Ans: To help AI agents systems where they hallucinate, misinterpret or any ambiguity in decision making process. So we use HITL to add accountability on top it. In simple words rather then making any vulnerable, wrong or ambiguity decision - AI agents handover to humans.

Q. How HITL works in LangGraph?

Ans: we use `interrupt()` function for HITL in LangGraph. So the process is with that function LangGraph pause the execution then save the current state and prepare a message and send to the frontend, then frontend receives that message and showed to the user then send that message to backend again and calling invoke function.

---

# Subgraphs

- A subgraph in LangGraph usually means a graph that is embedded and executed as a node inside another graph.


### Why Subgraphs are needed?

1. Error Isolation: With subgraphs errors logging becomes much more reliable as easy for debugging rather than single graph.

2. State Separation: With subgraphs we can easily track every state separately and it super easy for debugging / error handling.

3. Observability: Very easy to debug with evaluations tools like LangSmith / LangFuse.


### Types of Subgraphs

1. Invoke a graph as a node: We invoke subgraph directly inside the parent node graph with this approach we get two different states.

2. Add a graph as a node: We set entire subgraph as a replacement of a specific node in parent graph and we get shared state with this approach.


---

# LLM Memory

- A LLM at inference is just a parameterized function "y = fθ(x)".

1. y = output tokens

2. θ = parameters (like usually trained with fixed dataset like billions)

3. x = input tokens (prompt)

- but this parameter (f) is stateless.


### Context Window

- The context window is the amount of text an LLM can read and remember at one time before answering.


### In-context learning

- In-context learning is an technique where LLM can answer from the hidden patterns inside the input prompt itself, in addition to its trained parametric knowledge, to generate an answer.


### Short-term Memory

- This is nothing but a buffer memory it takes whole conversational history for temporary cases.


***Solutions in LangGraph***

- We can use `InMemory` class in LangGraph but only saves in RAM on restart all conversations will vanish.

N number of conversations memory

- But we can use `trim_meesages()` function where we can save n number of conversations like max tokens another function named `count_token_approximately()` help us to track conversations and perform trimming if conversations cross the threshold of max tokens. So this approach we ignore the last conversations not delete them entirely.

Summary based Memory

- We prepare summary of initial messages > max conversations limit then delete those messages from state as well.

***Problems***

- It is fragile means it vanishes if your network / app restart.

- The context window will explode if you cross limit of the LLM because you're basically appending every new messages to the memory so at some point it will surpass the limit of context window.

- STM is thread-scope which is the problem too like we can't perform any semantic based cross answering across multiple chats as they bound the specific thread id which can only work within chat. So basically STM is not personalize, it treats you different version every time for newer chats.


### Long-Term Memory

- Here we store memory in a selective way and it's truly personalize. (remembered who we are, what we like, and what we discussed across the chats).

***Types***

1. Episodic Memory (what happened): past events, and experiences, across the chats where STM stuck usually tied to time or context.

2. Semantic Memory (what is true): It depends on facts, knowledge and genuine and stable information which are not tied to the single event.

3. Procedural Memory (how to do things): It gives strategies, rules, plans and learned behaviours so it enables compounding learning over the time.


***How it works?***

- It divided in 4 steps.

1. Creation/update: It is collect worthful information beyond the current conversation ideally user messages, model responses and tool outcomes. So in this step we extract only essential information, eliminate noise, decide scope (user/agent/app) and decide to create/update or ignore conversations history.

2. Storage: Here we store the conversations memory so writing memory get durable store, retrieval becomes smooth and it survives restarts / crashes. We can use a relational DB, a key-value store like JSON, a log file like .txt or vector DB for semantic search, so it depends what kind of information want to store.

3. Retrieval: So it decide what to remember based on current situation. During retrieving it looks at the current input, decides whether need memory, searched memory or select a small, relevant subset so retrieval is selective not exhaustive.

4. Injection: This will decide how does memory influence the LLM, so we can't directly inject LTM to LLM. LTM -> STM -> system prompt -> context window -> LLM.


### Challenges

1. Deciding what is worth remembering because user's conversations may comes with the noise.

2. retrieving the right memory at the right time.

3. Orchestrating the entire system.


- Some of libraries we can use to tackle like Lanmem(part of LangChain family), memo and supermemory.

- Also Google started in that are to include this LTM Memory feature inside the LLM to make them stateful. "Titans + MIRAS: helping AI have long-term memory".


### Implementation of Long-Term Memory (LTM)

LTM persists facts about a user **across threads**.
- **Checkpointer (STM):** saves conversation state for a single `thread_id`.
- **Store (LTM):** saves user knowledge across all threads (keyed by `user_id` or similar).

### Core Concepts
- **`BaseStore`:** abstract interface defining `put()` (create/overwrite), `get()`, `search()`, and `delete()`. (Use `aput`, `aget`, `asearch`, `adelete` in async nodes.)
- **Namespace + Key:** every entry lives under a tuple namespace (like a folder path, e.g. `("user_123", "memories")`) and a string `key` (filename), holding a JSON/dict value.
- **Semantic search:** if you configure an embedding model on the store, `search(namespace, query="...")` finds memories by meaning instead of just exact keys.

### Store Implementations
- **`InMemoryStore()`** — RAM only, wiped on restart. Use for quick prototypes/tests.
- **`PostgresStore()`** — persistent DB (supports `pgvector` for semantic search). Production-ready.
- **`RedisStore()`** — fast persistence + search. Production-ready.

### Practical Example
```python
from langgraph.store.memory import InMemoryStore
from langgraph.store.base import BaseStore
from langchain_core.runnables import RunnableConfig
from langgraph.graph import StateGraph, MessagesState, START, END

# 1. Initialize store (swap with PostgresStore/RedisStore for prod)
store = InMemoryStore()

# 2. Define a node that writes & reads LTM
def chat_node(state: MessagesState, config: RunnableConfig, *, store: BaseStore):
    user_id = config["configurable"]["user_id"]
    namespace = (user_id, "memories")
    
    # Save a preference (overwrite if key already exists)
    store.put(namespace, "pref_food", {"food": "Italian"})
    
    # Search memories (works across ANY thread for this user)
    memories = store.search(namespace, query="dinner preferences")
    return {"messages": [f"Remembered: {memories[0].value}"]}

# 3. Compile graph with the store attached
builder = StateGraph(MessagesState)
builder.add_node("chat", chat_node)
builder.add_edge(START, "chat")
builder.add_edge("chat", END)
graph = builder.compile(store=store)

# 4. Run across two different threads with the same user_id
config_t1 = {"configurable": {"thread_id": "thread-1", "user_id": "alice"}}
config_t2 = {"configurable": {"thread_id": "thread-2", "user_id": "alice"}}

graph.invoke({"messages": ["I love Italian food"]}, config_t1)
graph.invoke({"messages": ["What should I eat for dinner?"]}, config_t2)
# Output in thread-2 still recalls: {"food": "Italian"}

```

***In LangGraph, Short-Term Memory uses a Checkpointer for the current chat, while Long-Term Memory uses a Store (InMemory, Postgres, or Redis) organized by namespace + key so the bot remembers the user across all chats.***
