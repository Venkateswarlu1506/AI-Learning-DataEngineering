# 1. AI vs Machine Learning

## Artificial Intelligence

**Artificial Intelligence (AI)** is the broad field of building computer systems that perform tasks commonly associated with human intelligence: understanding language, recognising patterns, reasoning, solving problems, and making decisions.

AI can use explicit rules, search, logic, machine learning, or combinations of these methods.

## Machine Learning

**Machine Learning (ML)** is a subset of AI in which a system learns patterns from data and uses those patterns to make predictions or decisions on new inputs, rather than depending only on developers writing an explicit rule for every situation.

## Relationship between the terms

- **AI:** the broad field.
- **ML:** an approach within AI that learns from data.
- **Deep Learning:** a family of ML methods based on neural networks with multiple layers.
- **Generative AI:** systems that generate content such as text, images, audio, video, or code; many modern systems use deep learning.

These terms are related but not interchangeable.

## AI is not always ML

A ShopSphere discount rule might be:

```text
IF cart_total >= 100
THEN apply_discount = 10%
```

This is rule-based automation. A developer specified the behaviour; the system did not learn the rule from examples.

A recommendation model that learns from browsing and purchase histories to estimate which products a customer may like is an ML example.

A natural-language shopping assistant may combine a generative model with product search, business rules, and recommendation services.

## Comparison

| Aspect | Rule-based automation | Machine learning |
|---|---|---|
| Behaviour comes from | Explicit rules | Patterns learned from data |
| Changes when | Rules are changed | Model is retrained or updated |
| Useful when | Logic is clear and stable | Patterns are difficult to specify manually |
| ShopSphere example | Fixed discount threshold | Purchase-likelihood prediction |

## Delivery practitioner perspective

Before proposing ML, ask:
1. What business outcome needs improvement?
2. Could a deterministic rule solve the problem reliably?
3. Is there a pattern to learn from historical data?
4. Is suitable, representative data available?
5. How will quality and business impact be measured?
6. How will the solution be tested, deployed, monitored, and governed?

Using ML when a simple rule is sufficient adds avoidable data, evaluation, and operational complexity.

## Key takeaways

- AI is broader than ML.
- ML learns patterns from data.
- Deep Learning is a subset of ML.
- Generative AI creates new content.
- Rule-based automation can be useful without being ML.
- Choose the simplest approach that meets the business need.

## Quick self-check

1. Is a fixed discount rule necessarily ML? **No.** It is rule-based automation.
2. Is learning product preferences from purchase history an ML example? **Yes.**
3. Is every AI system a machine-learning system? **No.** AI includes non-learning approaches.
