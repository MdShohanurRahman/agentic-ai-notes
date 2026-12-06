# Glossary

Quick definitions. Click through for full notes.

| Term | Short definition | Full note |
| --- | --- | --- |
| **AI** | Machines performing tasks that look intelligent | [AI vs ML vs DL](01-foundations/01-ai-ml-dl-generative-ai.md) |
| **ML** | Systems that learn patterns from data | [AI vs ML vs DL](01-foundations/01-ai-ml-dl-generative-ai.md) |
| **DL** | ML using deep neural networks | [AI vs ML vs DL](01-foundations/01-ai-ml-dl-generative-ai.md) |
| **Generative AI** | Models that create new content (text, images, etc.) | [AI vs ML vs DL](01-foundations/01-ai-ml-dl-generative-ai.md) |
| **Training** | Learning phase that updates model weights from data | [Training vs Inference](01-foundations/02-training-vs-inference.md) |
| **Inference** | Using a trained model to answer a new request | [Training vs Inference](01-foundations/02-training-vs-inference.md) |
| **Neural network** | Layered network of weighted units that transform inputs | [Neural Networks](01-foundations/03-neural-networks.md) |
| **Self-supervised learning** | Learning by creating labels from the data itself | [Self-Supervised Learning](01-foundations/04-self-supervised-learning.md) |
| **NLP** | Computer processing of human language | [NLP Evolution](01-foundations/05-nlp-evolution.md) |
| **LLM** | Large model trained to predict tokens in language | [What is an LLM](02-llm-internals/01-what-is-an-llm.md) |
| **Token** | Small text unit the model reads/writes | [Tokens](02-llm-internals/02-tokens.md) |
| **Context window** | Max tokens the model can consider at once | [Context Window](02-llm-internals/03-context-window.md) |
| **Embedding** | Numeric vector representing meaning | [Embeddings](02-llm-internals/04-embeddings-and-vectors.md) |
| **Vector** | Ordered list of numbers | [Embeddings](02-llm-internals/04-embeddings-and-vectors.md) |
| **Attention** | Mechanism that focuses on relevant tokens | [Attention & Transformers](02-llm-internals/05-attention-and-transformers.md) |
| **Transformer** | Architecture stacking attention + feed-forward blocks | [Attention & Transformers](02-llm-internals/05-attention-and-transformers.md) |
| **Open model** | Model weights you can host yourself (per license) | [Open vs Closed](02-llm-internals/06-open-vs-closed-models.md) |
| **Closed model** | Model mainly consumed through a vendor API | [Open vs Closed](02-llm-internals/06-open-vs-closed-models.md) |
| **Hallucination** | Fluent but false/unsupported model output | [Hallucinations](02-llm-internals/07-hallucinations.md) |
| **Temperature** | Controls randomness of generation | [Temperature](02-llm-internals/08-temperature-and-prompting-basics.md) |
| **Prompting** | Instructing the model with natural language | [Prompting](03-making-llms-useful/01-prompting-and-few-shot.md) |
| **Few-shot** | Including examples inside the prompt | [Prompting](03-making-llms-useful/01-prompting-and-few-shot.md) |
| **System prompt** | Durable role/rules message for the model | [System Prompts](03-making-llms-useful/02-system-prompts-and-roles.md) |
| **Chain of Thought** | Step-by-step reasoning before the final answer | [CoT](03-making-llms-useful/03-chain-of-thought.md) |
| **Context engineering** | Selecting and shaping what enters the context window | [Context Engineering](03-making-llms-useful/04-context-engineering.md) |
| **Fine-tuning** | Extra training that changes model weights for your task | [Fine-Tuning](03-making-llms-useful/05-fine-tuning.md) |
| **RAG** | Retrieve relevant docs, then generate with them | [RAG](03-making-llms-useful/07-rag-pipeline-and-chunking.md) |
| **Chunking** | Splitting documents into searchable pieces | [RAG](03-making-llms-useful/07-rag-pipeline-and-chunking.md) |
| **Vector database** | Store/search embeddings by similarity | [Vector DBs](03-making-llms-useful/08-vector-databases.md) |
| **Structured output** | Forcing machine-readable formats like JSON | [Structured Output](03-making-llms-useful/09-structured-output.md) |
| **Multimodal** | Models handling multiple data types (text/image/audio) | [Multimodal](03-making-llms-useful/10-multimodal-models.md) |
| **Reasoning model** | Model optimized for harder multi-step problems | [Reasoning & SLMs](03-making-llms-useful/11-reasoning-models-and-slms.md) |
| **SLM** | Small Language Model — compact and cheaper | [Reasoning & SLMs](03-making-llms-useful/11-reasoning-models-and-slms.md) |
| **Local model** | Model running on your machine/private server | [Local Models](03-making-llms-useful/12-local-models.md) |
| **Chat memory** | Stored recent conversation turns | [Chat Memory](04-tools-and-mcp/01-chat-memory.md) |
| **Tool calling** | Model requests your app to run a function | [Tool Calling](04-tools-and-mcp/02-tool-calling.md) |
| **MCP** | Protocol for connecting AI apps to tools/resources | [MCP](04-tools-and-mcp/03-mcp.md) |
| **AI agent** | Goal-driven LLM system that acts with tools in a loop | [What is an Agent](05-agentic-ai/02-what-is-an-ai-agent.md) |
| **Agentic AI** | Systems/designs built around agent autonomy (one or many) | [Single vs Agentic](05-agentic-ai/05-single-vs-agentic-system.md) |
| **ReAct loop** | Thought → Action → Observation cycle | [Thought-Action-Observation](05-agentic-ai/03-thought-action-observation.md) |
| **Planning** | Breaking a goal into steps before/while acting | [Planning & Reflection](05-agentic-ai/04-planning-and-reflection.md) |
| **Reflection** | Checking results and revising the plan | [Planning & Reflection](05-agentic-ai/04-planning-and-reflection.md) |
| **Multi-agent** | Multiple specialized agents collaborating | [Multi-Agent](05-agentic-ai/06-multi-agent.md) |
| **Workflow** | Code-defined path of steps | [Workflows vs Agents](05-agentic-ai/07-workflows-vs-agents.md) |
| **Supervisor** | Orchestrator agent that routes work to specialists | [Supervisor](05-agentic-ai/08-supervisor-pattern.md) |
| **Guardrails** | Controls that constrain AI inputs/outputs/actions | [Guardrails](06-safety-and-efficiency/01-guardrails.md) |
| **Distillation** | Teacher model trains a smaller student model | [Distillation](06-safety-and-efficiency/02-knowledge-distillation.md) |
| **Quantization** | Reducing numeric precision of weights | [Quantization](06-safety-and-efficiency/03-quantization.md) |

[Back to roadmap](00-roadmap.md)
