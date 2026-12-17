# Topic 1 — What is Generative AI?

## Learning objectives

By the end of this topic, you should be able to:
1. Explain Generative AI in simple and technical terms.
2. Describe at a high level how Generative AI systems work.
3. Distinguish AI, Machine Learning, Deep Learning and Generative AI.
4. Explain models, training data, prompts and generated outputs.
5. Identify capabilities, limitations and practical business uses.

## 1. Definition

**Generative Artificial Intelligence (Generative AI or Gen AI) refers to AI systems designed to generate new content in response to an input or context.** The output may be text, images, audio, video, code or structured data.

Modern Generative AI systems commonly use deep-learning models trained on large datasets. During training, the model learns statistical patterns and relationships in the data. At generation time, it uses those learned patterns together with the supplied input to produce an output.

Examples of requests:
- Write a professional email requesting a project update.
- Generate an image of a modern smart home.
- Summarise a long document.
- Explain a SQL query in plain language.
- Draft Python code to read a CSV file.

The generated result is new output. It is not necessarily a copied passage or a verified fact.

## 2. Generative AI versus predictive or traditional AI

Consider ShopSphere, a fictional e-commerce company.

| Predictive or analytical AI use | Generative AI use |
|---|---|
| Predict whether a customer is likely to purchase | Draft a personalised product explanation |
| Classify a transaction as suspicious or genuine | Explain a fraud alert in natural language |
| Estimate delivery duration | Compose a customer-friendly delivery update |
| Group customers into behavioural segments | Draft a campaign message for a selected segment |

A useful distinction:
- Predictive systems commonly estimate a value, probability, category, ranking or group.
- Generative systems create content such as a response, explanation, image or code.

These are not mutually exclusive categories. A business application can combine predictive ML, Generative AI, databases, search and deterministic business rules.

## 3. Relationship between AI, ML, Deep Learning and Generative AI

- **Artificial Intelligence (AI):** the broad field of building computer systems that perform tasks associated with capabilities such as reasoning, perception, language understanding or decision-making.
- **Machine Learning (ML):** an area of AI in which systems learn patterns from data to make predictions or decisions.
- **Deep Learning (DL):** a family of ML methods based on neural networks with multiple layers.
- **Generative AI:** AI systems designed to generate new content. Many current high-capability Generative AI systems are based on deep learning.

A common simplified relationship is AI → ML → Deep Learning, with many modern Generative AI models built using Deep Learning. This is a learning simplification, not a claim that every generative method must use the same architecture or that all AI is generative.

## 4. How does Generative AI work?

At a high level, there are two broad stages.

### Stage A — Training

1. A model architecture is selected.
2. A training process exposes the model to a large dataset.
3. The model adjusts internal parameters to learn patterns that help it perform its training objective.
4. The resulting trained model can be used for inference (generating outputs).

For example, a language model may be trained to predict the next token in a sequence. Repeating this learning process across many examples helps it learn statistical relationships among words, phrases and other tokens.

Training is computationally intensive and is usually performed before an application user submits an ordinary prompt.

### Stage B — Inference or generation

1. A user or application provides an input.
2. The input is converted into a representation the model can process.
3. The model computes a likely continuation or output based on its learned parameters and the supplied context.
4. The output is returned to the application.
5. The application may validate, filter, format or review the output before presenting or using it.

**Training** is the learning process. **Inference** is using the trained model to generate an output.

## 5. Important terminology

| Term | Meaning | Example |
|---|---|---|
| Model | The trained computational system that generates output | A language model |
| Training data | Data used during model training | Text, code or image datasets |
| Parameters | Internal learned numerical values of a model | Weights adjusted during training |
| Prompt | Input or instructions supplied to guide a generation | “Explain this SQL query” |
| Context | Information available to the model for the current task | Product details and conversation history |
| Token | A unit of text processing; it may be a word, part of a word or punctuation | A short text fragment |
| Output / completion | Content generated by the model | A product description |
| Inference | Running a trained model to produce output | Generating an answer to a customer question |

A prompt is not necessarily just one sentence. It may contain instructions, user input, examples and relevant context.

## 6. Types of content generation

### Text generation
Creates answers, summaries, reports, emails, explanations and code.

### Image generation
Creates visual content from text instructions or other supported inputs.

### Audio generation
Can create synthetic speech or other audio outputs. Related audio systems may also transcribe or transform speech.

### Video generation
Creates or transforms video content, depending on model capability.

### Code generation
Creates code, tests, explanations or code transformations. Generated code still requires review and testing.

### Multimodal generation
Some models can work across multiple modalities, such as text and images, or text and audio. Capabilities vary by model.

## 7. ShopSphere example — product description generation

Business requirement: reduce the time required to draft product descriptions.

A possible workflow:
1. An employee enters approved product attributes.
2. ShopSphere validates required fields and permissions.
3. The application provides the attributes and writing instructions to a Generative AI model.
4. The model drafts a description.
5. The application checks the output against business requirements.
6. An employee reviews and approves the description before publication.

Example input:
- Product: Wireless headphones
- Features: Noise cancellation, 30-hour battery life
- Tone: Clear and customer-friendly
- Constraint: Do not add specifications that were not supplied

Example output could be a short marketing description based on those facts.

The model should not invent unsupported claims such as waterproof ratings, warranty periods or compatibility details. The application should treat the generated description as a draft, not as an automatically verified product record.

## 8. What Generative AI can and cannot do

### It can
- Draft and transform content.
- Summarise supplied information.
- Explain concepts and code.
- Generate images or other media where supported.
- Extract or organise information into structured formats.
- Assist with brainstorming and analysis.

### It cannot be assumed to
- Always produce factually correct information.
- Know private or current business data that has not been provided or made accessible.
- Understand the real-world meaning of every response as a human would.
- Execute business transactions without suitable integrations and permissions.
- Produce unbiased or safe results automatically.
- Replace testing, review, governance or accountability.

Generative AI can produce plausible-sounding but incorrect statements. This is often called a hallucination. The risk is particularly important in high-impact business processes.

## 9. Why businesses use Generative AI

Potential business benefits include:
- Faster first drafts and content production.
- Easier access to information through natural-language interfaces.
- Summarisation of lengthy material.
- Support for developers and analysts.
- More natural customer-support experiences.
- Assistance with repetitive knowledge-work tasks.

Benefits depend on the use case, data quality, evaluation, controls and workflow design. Adoption should be justified by measurable outcomes rather than novelty.

## 10. TDLC perspective

| TDLC stage | Generative AI considerations |
|---|---|
| Requirements | Define the task, users, expected outcome and unacceptable behaviour |
| Data analysis | Identify approved data, sensitive information and data quality |
| Design | Decide where the model fits and what context or integrations are needed |
| Development | Construct prompts, connect model services and handle outputs |
| Testing | Evaluate accuracy, relevance, safety, robustness and failure cases |
| Deployment | Secure credentials, configuration, access and model versions |
| Operations | Monitor quality, latency, cost, incidents, drift and user feedback |

## 11. Key takeaways

1. Generative AI creates new content in response to input and context.
2. Many modern Generative AI systems use deep-learning models.
3. Training teaches a model patterns; inference uses the trained model to generate output.
4. A prompt guides the model, while context supplies information relevant to the task.
5. Generated content may be useful but is not automatically true or safe.
6. Business applications need validation, permissions, governance and human oversight appropriate to the risk.
7. Generative AI often works alongside predictive ML, search, databases and ordinary software.

## 12. Knowledge check

1. Define Generative AI in your own words.
2. What is the difference between training and inference?
3. How is Generative AI different from a predictive ML model?
4. Explain the relationship between AI, ML, Deep Learning and Generative AI.
5. What is a prompt? How is it different from context?
6. What is a token?
7. Give two examples of content that Generative AI can generate.
8. Why should ShopSphere review an AI-generated product description before publishing it?
9. What is a hallucination?
10. Name two responsibilities that remain with the application team even when a model is used.

## 13. Reflection

In your own words, describe how ShopSphere could use Generative AI to draft product descriptions while ensuring the final published information remains accurate and approved.

**Next official topic:** History and future of Gen AI.
