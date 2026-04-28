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

### Writing Strategies for Long-Term Memory

| aspect | hot path | background |
| :--- | :--- | :--- |
| **when** | during user interaction | after response delivered |
| **timing** | real-time, blocks response | separate background process |
| **pros** | immediate availability, user transparency, always synchronized | no latency impact, separation of concerns, scalable batch processing |
| **cons** | adds response latency, agent multitasking burden, error propagation risk | delayed availability, timing complexity, no user visibility |
| **best for** | critical preferences, explicit memory commands | complex extraction, high-volume applications |
