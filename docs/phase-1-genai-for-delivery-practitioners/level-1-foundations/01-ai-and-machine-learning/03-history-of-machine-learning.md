# 3. A Short History of Machine Learning

## Why the history matters

Modern AI is the result of decades of ideas, experiments, setbacks, and improvements in data, algorithms, and computing. This history helps explain why modern ML and Generative AI became practical when they did.

## Milestones

| Period / year | Milestone | Why it matters |
|---|---|---|
| 1943 | McCulloch and Pitts proposed a mathematical model of an artificial neuron | Early theoretical foundation for neural networks |
| 1950 | Alan Turing published *Computing Machinery and Intelligence* | Framed questions about machine intelligence and proposed the imitation game |
| 1959 | Arthur Samuel helped popularise “machine learning” | His checkers program demonstrated learning from experience |
| Late 1950s–1960s | Early perceptron research associated with Frank Rosenblatt | Important early work on trainable neural models |
| 1970s | Period commonly called an AI winter | Expectations exceeded capabilities and resources; funding and interest declined |
| 1970s–1980s | Expert systems | Encoded specialist knowledge as rules for narrow domains |
| 1990s | Statistical ML methods gained practical importance | Decision trees, support vector machines, Bayesian approaches, and ensembles matured |
| 1997 | IBM Deep Blue defeated chess champion Garry Kasparov | Landmark in AI search and game-playing, not a modern ML breakthrough |
| 2000s | Growth of large datasets, distributed computing, and cloud infrastructure | Made large-scale data processing and training more practical |
| 2012 | AlexNet achieved a major ImageNet image-recognition result | Demonstrated the impact of deep neural networks and GPU-based training |
| 2016 | DeepMind's AlphaGo defeated Go champion Lee Sedol | Combined deep learning, search, and reinforcement learning |
| 2017 | Transformer architecture introduced in *Attention Is All You Need* | Became a key foundation for modern language models |
| 2018–2020 | GPT-1, GPT-2, and GPT-3 | Demonstrated the scaling of generative pre-trained language models |
| 2022 onward | ChatGPT and broad Generative AI adoption | Brought conversational generative systems to a wide audience |
| 2020s | Multimodal and agentic systems | Systems increasingly work across modalities and can use tools for multi-step tasks |

This is a simplified timeline; many parallel research contributions are not listed.

## Important ideas

### AI winters

An **AI winter** is a period when enthusiasm, investment, and funding for AI research declined. Early systems could solve narrow problems but struggled with broader expectations, limited data, limited computing power, and real-world complexity.

### Expert systems

An **expert system** uses knowledge encoded by people, often as rules:

```text
IF transaction_amount is unusually high
AND billing_country differs from account_country
THEN flag transaction for review
```

This can be useful when domain rules are known and stable. It differs from ML because the rule is supplied explicitly rather than learned from examples. Production fraud systems may combine rules and ML.

### Why data and computing power mattered

Deep learning can require large datasets and substantial computation. Improvements in GPUs, storage, distributed systems, and access to digital data made larger neural-network training practical.

### Transformers

The Transformer uses attention mechanisms to model relationships among elements in a sequence. It became a major foundation for modern language models and many multimodal systems.

### Generative AI and Agentic AI

- **Generative AI** focuses on producing content such as text, code, or images.
- **Agentic AI** describes systems that can pursue goals through steps such as planning, calling tools, observing results, and deciding what to do next.

Generation alone does not make a system an agent. Tool permissions, validation, monitoring, and human oversight matter in real deployments.

## ShopSphere through the timeline

- A rule-based fraud check resembles an expert-system approach.
- As ShopSphere gathers transaction and customer history, statistical ML can learn patterns that are hard to express as fixed rules.
- Deep learning can support product-image understanding.
- A Transformer-based assistant can explain product information in natural language.
- An agentic workflow could retrieve an order status and initiate an approved support process, subject to permissions and checks.

## Key takeaways

- AI developed through multiple waves, not one sudden invention.
- Expert systems rely on explicitly encoded knowledge.
- Statistical ML learns patterns from data.
- Data scale and computing advances helped deep learning.
- Transformers are a key foundation of modern Generative AI.
- Agentic systems add goal-directed tool use and multi-step execution, and therefore need controls.

## Check your understanding

Be able to explain:
1. Why early AI experienced periods of reduced funding and interest.
2. How an expert system differs from an ML model.
3. Why data and GPUs helped deep learning.
4. Why Transformers were an important milestone.
5. Why an agentic workflow is more than text generation.
