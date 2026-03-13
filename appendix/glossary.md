# Glossary

### 1. The Core Architecture

- **LLM (Large Language Model)**: The engine. A neural network trained on massive datasets to predict the next token in a sequence. For devs, it’s less about "truth" and more about probabilistic reasoning and pattern matching.
- **Probabilistic Reasoning**: The model's ability to predict the most likely "correct" continuation of a thought based on statistical patterns rather than rigid logic rules.
- **Stochastic vs. Deterministic**: Understanding that AI outputs vary (stochastic) compared to traditional code (deterministic).
- **Context Window**: The "RAM" of the AI. It defines how much code or documentation the model can "keep in mind" at one time. If your project exceeds this, the model starts "forgetting" the beginning of the file.
- **Tokens**: he basic units of text (usually ~0.75 words) that models process. Understanding tokens is key to managing API costs and performance.
- **Tokenization**: How the model "reads"—turning strings into numerical weights.

### 2. Retrieval & Context Management

- **RAG (Retrieval-Augmented Generation)**: A technique that gives an LLM access to external data (like your company’s private API docs) without retraining the model. It "looks up" relevant snippets and feeds them to the LLM to ground the answer in facts.
- **MCP (Model Context Protocol)**: An open standard that allows AI assistants to securely connect to your local data and tools (like your IDE, GitHub, or Slack). It’s essentially a "USB port" for AI agents to talk to your dev environment.
- **Vector Database**: A specialized database that stores data as "embeddings" (mathematical coordinates). This allows the AI to find code based on semantic meaning (e.g., finding "user login" logic) rather than just keyword matches.

### 3. Prompting & Interaction

- **Prompt Engineering**: The craft of refining inputs to get better outputs. For engineers, this moves beyond "asking nicely" to techniques like Few-Shot Prompting (giving examples) or Chain of Thought (asking the AI to think step-by-step).
- **Chain of Thought (CoT)**: Forcing the AI to reason through a problem before outputting code.
- **System Prompt**: The "hidden" instructions that define the AI's persona and constraints (e.g., "You are a Senior Go Developer who prioritizes memory safety").
- **Temperature**: The "randomness" setting; 0.0 is best for code logic.
- **Hallucination**: When a model generates confident but syntactically or logically incorrect code. In a professional setting, this is the primary reason why Human-in-the-loop (HITL) review is non-negotiable.

### 4. The Agentic Era

- **AI Agent**: An autonomous or semi-autonomous system that doesn't just chat, but acts. An agent can plan a refactor, run a test, see the error, and attempt a fix without constant human prompts.
- **In-Context Learning**: The ability of a model to learn a new pattern or library just by seeing examples provided within the current chat session, without needing a permanent update to its weights.
- **Agentic Loop**: The self-correcting cycle of Plan -> Act -> Observe -> Refine.
- **SLM (Small Language Model)**: Highly efficient models (like Phi or Llama-Small) that can run locally on a developer's machine. Great for privacy-sensitive tasks or simple autocomplete.

> While the LLM provides the "brainpower," MCP and RAG provide the "eyes and ears." Without context, the smartest model is just a genius in a dark room.
