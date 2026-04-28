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

Types of Long-Term Memory:
- Semantic memory: facts and knowledge
- Episodic memory: past experiences and events (historical interactions, task records)
- Procedural memory: instructions and rules

### Writing Strategies for Long-Term Memory

| aspect | hot path | background |
| :--- | :--- | :--- |
| **when** | during user interaction | after response delivered |
| **timing** | real-time, blocks response | separate background process |
| **pros** | immediate availability, user transparency, always synchronized | no latency impact, separation of concerns, scalable batch processing |
| **cons** | adds response latency, agent multitasking burden, error propagation risk | delayed availability, timing complexity, no user visibility |
| **best for** | critical preferences, explicit memory commands | complex extraction, high-volume applications |
