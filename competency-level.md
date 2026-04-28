### Memory

- Short Term Memory
scope: current conversation/session only
duration: temporary
purpose: maintain context within a single iteration
implementation: in memory 

What to store
- conversation history
- working state
- task completion checkpoint

- Long Term Memory
scope: across multiple sessions and conversations
duration: persistent
purpose: build knowledge, remember user preferences
implementation: databases, vector store, knowledge graph
examples: user profile, learned facts, historical interactions

### Memory Distinctions

- **Semantic Memory**: This is the agent's knowledge base of facts, concepts, and the relationships between them. It's like a textbook or encyclopedia. For example, knowing that "Paris is the capital of France" is semantic memory.

- **Episodic Memory**: This refers to the agent's memory of specific events or "episodes" from its past interactions. It's autobiographical. For example, remembering "the user asked me to write a poem yesterday" is an episodic memory.

- **Procedural Memory**: This is the agent's memory of how to perform tasks or follow procedures. It's the "how-to" knowledge. For example, knowing the steps to take to book a flight, or the syntax of a programming language, is procedural memory.


### Agent Architectures

#### Single-Agent Architecture

A single-agent architecture consists of one autonomous agent responsible for handling all tasks and making all decisions. It operates independently to perceive its environment, process information, and execute actions to achieve its goals.

-   **Structure**: Monolithic, with a single control loop or decision-making engine. The popular ReAct (Reasoning and Acting) framework is a classic example of this, where a single agent goes through a Thought-Action-Observation loop.
-   **Example**: A chatbot that answers user queries, a personal assistant that manages a calendar, or a simple game-playing AI.

-   **Pros**:
    -   **Simplicity**: Easier to design, implement, and debug.
    -   **Predictability**: Centralized control leads to more straightforward and traceable behavior.
    -   **Low Overhead**: No need for inter-agent communication protocols.

-   **Cons**:
    -   **Single Point of Failure**: If the agent fails, the entire system stops.
    -   **Scalability Issues**: Can become overly complex and difficult to maintain as new capabilities are added.
    -   **Performance Bottlenecks**: Can struggle with tasks that require parallel processing.

#### Multi-Agent Architecture

A multi-agent architecture involves a system of multiple autonomous agents that interact with each other to solve a problem or achieve a common goal. These agents can communicate, coordinate, and negotiate to perform tasks that are beyond the capabilities of any single agent.

-   **Structure**: Distributed and decentralized. Agents often have specialized roles or expertise.
-   **Example**: A team of agents for software development (e.g., a planner, a coder, a tester), a smart grid managed by agents controlling energy distribution, or a simulation of a complex ecosystem.

### When to Choose Each Architecture

| Characteristic | Best for Single-Agent | Best for Multi-Agent |
| :--- | :--- | :--- |
| **Task Complexity** | Simple, well-defined, and can be handled by a single entity. | Complex, requires diverse skills, can be broken down into sub-tasks. |
| **Environment** | Stable and predictable. | Dynamic, uncertain, and requires parallel processing. |
| **Scalability** | Limited. Adding more capabilities can make the single agent overly complex. | High. New agents can be added to handle new tasks or increase capacity. |
| **Robustness** | A single point of failure. If the agent fails, the system fails. | More resilient. The system can often continue functioning even if some agents fail. |
| **Specialization** | Generalist approach, the agent must know how to do everything. | Allows for specialized agents, each an expert in a specific domain. |
