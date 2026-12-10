# Generative AI Guide with Interview Questions and Answers

*A practical introduction to Generative AI, large language models, prompting, RAG and agents, followed by interview questions with model answers.*

## 1. What is Generative AI?

Generative AI (GenAI) refers to models that create new content (text, code, images, audio, video) by learning patterns from large amounts of training data. Traditional machine learning mostly *predicts or classifies* (spam or not spam); generative models *produce* (write the email).

**Common applications**

- Chat assistants and customer support
- Code generation, review and test generation
- Summarisation, translation and content drafting
- Search and question answering over company documents
- Image, audio and video generation
- Data extraction from documents
- Test automation and QA assistance

## 2. Key Terminology

| Term | Meaning |
|---|---|
| LLM | Large Language Model: a neural network trained on huge text corpora to predict the next token |
| Token | A chunk of text (word or word piece) the model reads and writes |
| Context window | Maximum number of tokens the model can consider at once (prompt plus response) |
| Prompt | The input instruction and context given to the model |
| Embedding | A numeric vector that represents the meaning of text, images or other data |
| Vector database | Storage optimised for similarity search over embeddings |
| Inference | Running a trained model to get outputs |
| Fine-tuning | Further training a model on specific data |
| Hallucination | Confident but incorrect or invented output |
| Temperature | Setting that controls randomness of output |
| RAG | Retrieval-Augmented Generation |
| Agent | An LLM-driven system that plans and uses tools to complete tasks |

## 3. How LLMs Work (Simplified)

1. **Tokenisation**: text is split into tokens and converted to numbers.
2. **Embeddings**: each token becomes a vector.
3. **Transformer layers**: using *self-attention*, the model weighs how every token relates to every other token in the context.
4. **Next-token prediction**: the model outputs a probability distribution over possible next tokens.
5. **Sampling**: one token is chosen (influenced by temperature, top-p, top-k), appended, and the process repeats.

**Training stages**

- **Pre-training**: learning language patterns from massive datasets.
- **Instruction tuning / supervised fine-tuning**: learning to follow instructions from curated examples.
- **Alignment (such as RLHF or similar methods)**: shaping behaviour to be helpful, honest and safe using human or AI feedback.

## 4. Important Model Concepts

- **Transformer**: the architecture behind modern LLMs, introduced in the paper "Attention Is All You Need".
- **Self-attention**: lets each token look at all others to build context-aware meaning.
- **Encoder vs decoder**: encoders (BERT-style) understand text; decoders (GPT-style) generate text; encoder-decoder models (T5-style) translate or transform.
- **Multimodal models**: handle several input types such as text, images and audio.
- **Diffusion models**: generate images by gradually removing noise.
- **Open vs closed models**: open-weight models can be self-hosted; closed models are accessed via API.

**Sampling parameters**

| Parameter | Effect |
|---|---|
| Temperature | Low (0 to 0.3) gives focused, repeatable output; high (0.8+) gives more varied, creative output |
| Top-p | Samples only from the smallest set of tokens whose cumulative probability reaches p |
| Top-k | Samples only from the k most likely tokens |
| Max tokens | Upper limit on response length |
| Stop sequences | Strings that end generation |

## 5. Prompt Engineering

A prompt is a program written in natural language. Good prompts are clear, specific and structured.

**A strong prompt usually contains**

1. **Role or context**: who the model should act as and the situation.
2. **Task**: exactly what to do.
3. **Input data**: the material to work on, clearly separated.
4. **Constraints**: length, tone, things to avoid.
5. **Output format**: JSON, table, bullet list, etc.
6. **Examples**: one or more sample inputs and outputs.

**Techniques**

- **Zero-shot**: instructions only, no examples.
- **Few-shot**: include a few examples to show the pattern.
- **Chain-of-thought**: ask the model to reason step by step, which helps on logic and math.
- **Role prompting**: assign a persona such as "senior QA engineer".
- **Structured output**: request a strict JSON schema so results can be parsed.
- **Prompt chaining**: break a big task into several smaller prompts.
- **Self-consistency / verification**: sample several answers or ask the model to check its own work.

**Example**

```
You are a senior QA engineer.
Task: Write test cases for the login page described below.
Input: <requirements> ... </requirements>
Constraints: Cover positive, negative and boundary cases. Max 12 cases.
Format: A table with columns ID, Scenario, Steps, Expected Result.
```

## 6. Retrieval-Augmented Generation (RAG)

LLMs do not know your private data and can be out of date. RAG fixes this by retrieving relevant documents at question time and giving them to the model as context.

**Pipeline**

1. **Ingest**: collect documents (PDFs, wikis, tickets).
2. **Chunk**: split into passages (for example 300 to 800 tokens, with some overlap).
3. **Embed**: convert chunks to vectors with an embedding model.
4. **Store**: save vectors and metadata in a vector database (FAISS, Chroma, Pinecone, pgvector, Weaviate, Qdrant and others).
5. **Retrieve**: embed the user question and fetch the most similar chunks (often with hybrid keyword plus vector search and re-ranking).
6. **Generate**: send question plus retrieved chunks to the LLM and ask it to answer using only that context, ideally with citations.

**Why RAG vs fine-tuning**

| | RAG | Fine-tuning |
|---|---|---|
| Best for | Adding up-to-date or private knowledge | Changing style, format or behaviour |
| Updating knowledge | Just update the index | Requires retraining |
| Traceability | Can cite sources | Harder to trace |
| Cost | Lower | Higher |

**Common RAG problems**: poor chunking, irrelevant retrieval, missing metadata filters, context stuffed with noise, and the model ignoring the context. Improve with better chunking, hybrid search, re-ranking, query rewriting and evaluation sets.

## 7. Agents and Tool Use

An **agent** is an LLM that can decide which actions to take, call tools (search, databases, APIs, code execution, browsers), observe results and continue until a goal is met.

**Typical loop**: think, choose a tool, call it, read the result, decide the next step.

**Related ideas**

- **Function / tool calling**: the model returns a structured request such as `get_weather(city="Pune")`; your code runs it and returns the result.
- **Memory**: short-term (conversation) and long-term (stored facts or vector store).
- **Planning**: breaking goals into steps.
- **Multi-agent systems**: several specialised agents collaborating.
- **MCP (Model Context Protocol)**: an open standard for connecting models to tools and data sources.
- **Frameworks**: LangChain, LlamaIndex, LangGraph, Semantic Kernel, CrewAI, AutoGen.

**Safety for agents**: limit permissions, require human approval for risky actions, validate tool inputs, and log everything.

## 8. Fine-Tuning Overview

- **Full fine-tuning**: updates all model weights; expensive.
- **Parameter-efficient fine-tuning (PEFT)**: updates a small number of added parameters. **LoRA** and **QLoRA** are the most common.
- **When to fine-tune**: consistent style or format, domain-specific language, smaller faster models for a narrow task.
- **When not to**: when the problem is missing knowledge (use RAG) or unclear instructions (improve prompts first).

A sensible order of attack is **prompting first, then RAG, then fine-tuning**.

## 9. Evaluation and Quality

GenAI output is non-deterministic, so testing needs a different mindset.

- **Build an evaluation set** of representative questions with expected answers or criteria.
- **Metrics**: accuracy or correctness, faithfulness to sources (groundedness), relevance, completeness, toxicity, latency and cost.
- **LLM-as-a-judge**: use a model to score outputs against a rubric (validate it against human ratings).
- **For RAG**: measure retrieval quality (recall@k, precision) separately from answer quality.
- **Regression testing**: re-run the evaluation set whenever the prompt, model or data changes.
- **Tools**: Ragas, DeepEval, TruLens, LangSmith, promptfoo.
- **Human review** remains essential for high-stakes uses.

## 10. Risks, Safety and Responsible Use

| Risk | Mitigation |
|---|---|
| Hallucination | Ground answers with RAG, require citations, lower temperature, verify important facts |
| Prompt injection (malicious instructions hidden in input or documents) | Separate instructions from data, filter inputs, restrict tool permissions, never trust retrieved text as commands |
| Data leakage and privacy | Mask personal data, use enterprise agreements, control what is sent to the model |
| Bias and fairness | Test across groups, diversify data, add human oversight |
| Copyright and licensing | Check data sources and output usage policies |
| Over-reliance | Keep humans in the loop for decisions that matter |
| Cost and latency | Cache, use smaller models where possible, limit context size |

## 11. Learning Path

1. Python basics and REST APIs.
2. Use an LLM API: send prompts, set parameters, parse JSON output.
3. Prompt engineering practice on real tasks.
4. Embeddings, a vector database and a small RAG project over your own documents.
5. Tool calling and a simple agent (with LangChain, LangGraph or plain code).
6. Evaluation: build a test set and measure your system.
7. Deployment topics: caching, monitoring, guardrails, cost control.

**Good starter projects**: an FAQ chatbot over company documents, a test-case generator from requirements, a resume or document summariser, an SQL assistant, a log analysis helper.

## 12. Interview Questions and Answers

**Q1. What is Generative AI and how does it differ from traditional AI?**
Generative AI creates new content such as text, images or code by learning patterns from data. Traditional or discriminative AI mainly classifies or predicts from inputs, for example fraud detection or price forecasting.

**Q2. What is an LLM?**
A Large Language Model is a neural network, usually a transformer, trained on very large text datasets to predict the next token. At scale this gives abilities such as answering questions, summarising, translating and writing code.

**Q3. What is a token?**
A unit of text the model processes, often a word or part of a word. Costs, limits and context windows are measured in tokens. As a rough guide, one token is about three-quarters of an English word.

**Q4. What is the context window?**
The maximum number of tokens (input plus output) the model can handle in one request. Anything outside it is not seen by the model, so long documents need chunking or retrieval.

**Q5. Explain the transformer architecture and self-attention.**
Transformers process all tokens in parallel and use self-attention to let each token weigh the relevance of every other token, capturing long-range relationships. Stacked attention and feed-forward layers build rich representations of the text.

**Q6. What are embeddings and why are they useful?**
Embeddings are vectors that capture meaning so that similar items sit close together in vector space. They power semantic search, recommendations, clustering and RAG.

**Q7. What is a vector database?**
A database built to store embeddings and quickly find the nearest ones using similarity measures such as cosine similarity, usually with approximate nearest neighbour indexes. Examples: FAISS, Chroma, Pinecone, pgvector, Qdrant.

**Q8. What is RAG and why use it?**
Retrieval-Augmented Generation fetches relevant documents at query time and supplies them to the LLM as context. It reduces hallucinations, adds private and current knowledge without retraining, and allows citations.

**Q9. RAG vs fine-tuning: when do you choose which?**
Use RAG when the model needs facts, especially changing or private ones. Use fine-tuning to change behaviour, tone, format or to specialise on a narrow task. Many production systems combine both.

**Q10. What is hallucination and how do you reduce it?**
The model produces fluent but false or unsupported content. Reduce it by grounding with RAG, instructing the model to say "I don't know", requiring citations, lowering temperature, using validation checks and adding human review.

**Q11. What does temperature do?**
It scales randomness during sampling. Low values make output more deterministic and focused (good for extraction and code); high values make it more diverse and creative.

**Q12. Difference between top-p and top-k?**
Top-k limits sampling to the k most probable tokens. Top-p (nucleus sampling) limits it to the smallest set whose combined probability is at least p, so the candidate pool size adapts to the situation.

**Q13. What is prompt engineering? Give key techniques.**
Designing inputs to get reliable outputs. Techniques include clear instructions, role prompting, few-shot examples, chain-of-thought, structured output formats, delimiters, and breaking tasks into chained prompts.

**Q14. Zero-shot vs few-shot vs chain-of-thought?**
Zero-shot gives only instructions. Few-shot adds examples to show the desired pattern. Chain-of-thought asks for step-by-step reasoning, improving multi-step problems.

**Q15. How do you get structured output (JSON) reliably?**
Specify the schema in the prompt, give an example, use the provider's JSON mode or structured-output feature if available, validate the result with a schema validator, and retry or repair on failure.

**Q16. What is prompt injection and how do you defend against it?**
An attack where malicious text in user input or retrieved content tries to override the system's instructions. Defences: keep instructions and untrusted data separated, treat retrieved content as data, restrict tool permissions, validate outputs and actions, and use human approval for sensitive steps.

**Q17. How does chunking affect RAG quality?**
Chunks that are too large dilute relevance and waste context; too small lose meaning. Good chunking respects document structure (headings, paragraphs), uses moderate overlap and stores metadata for filtering.

**Q18. How do you improve retrieval in a RAG system?**
Tune chunk size, use better embedding models, add hybrid (keyword plus vector) search, re-rank results, rewrite or expand queries, apply metadata filters and evaluate on a labelled question set.

**Q19. What is an AI agent?**
An LLM-based system that plans, calls tools, observes results and iterates toward a goal. It differs from a simple chatbot by taking actions and managing multi-step workflows.

**Q20. What is function (tool) calling?**
The model outputs a structured request naming a function and arguments; the application executes it and returns the result to the model, which then continues. This connects LLMs to APIs, databases and code.

**Q21. What is MCP?**
The Model Context Protocol is an open standard that defines how AI applications connect to external tools and data sources in a consistent way, so one integration can work across different clients.

**Q22. What is LoRA?**
Low-Rank Adaptation is a parameter-efficient fine-tuning method that freezes the base model and trains small low-rank matrices added to some layers. It cuts memory and compute cost dramatically, and adapters are small and swappable.

**Q23. How do you evaluate a GenAI application?**
Build a labelled evaluation set, measure correctness, groundedness, relevance and safety, use LLM-as-judge with human calibration, check retrieval separately for RAG, track latency and cost, and re-run the suite after every prompt, model or data change.

**Q24. How would you test a non-deterministic system?**
Use fixed seeds or low temperature where possible, assert on properties (format, required facts, absence of banned content) rather than exact text, use semantic similarity and rubric-based scoring, and run multiple samples to measure consistency.

**Q25. What are the main risks of deploying GenAI?**
Hallucinations, prompt injection, privacy and data leakage, bias, intellectual property concerns, cost and latency, and over-reliance. Address them with guardrails, grounding, access controls, monitoring and human oversight.

**Q26. Open-source vs proprietary models?**
Open-weight models offer control, privacy and customisation but need infrastructure and expertise. Proprietary API models offer top capability and easy setup but involve cost, vendor dependence and data-sharing considerations.

**Q27. How can GenAI help in software testing?**
Generating test cases and test data from requirements, writing automation scripts, summarising defects and logs, suggesting locators or fixes for flaky tests, and creating API tests from specs. Outputs must be reviewed by a tester.

**Q28. How do you reduce cost and latency?**
Choose smaller models for simple tasks, shorten prompts and context, cache repeated results, stream responses, batch requests and route queries to different models by difficulty.

**Q29. What is a system prompt versus a user prompt?**
The system prompt sets persistent behaviour, role and rules for the assistant. The user prompt is the specific request in each turn. Systems should never rely on the system prompt alone for security.

**Q30. Explain a GenAI project you would build and how you would deliver it.**
A strong answer states the problem, data sources, architecture (for example RAG with a vector store and an LLM), evaluation plan, guardrails, deployment approach and how success is measured. Example: an internal policy assistant that ingests HR documents, answers with citations, and is evaluated on a set of 100 real questions.

## 13. Quick Revision Checklist

- Explain how an LLM generates text and what tokens, context window and temperature do.
- Draw the RAG pipeline from memory and discuss its failure points.
- Know prompting techniques and when to use each.
- Understand agents, tool calling and MCP at a conceptual level.
- Be able to compare prompting, RAG and fine-tuning.
- Have one small project and an evaluation story ready to discuss.
