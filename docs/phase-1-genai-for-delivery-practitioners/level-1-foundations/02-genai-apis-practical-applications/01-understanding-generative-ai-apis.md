# Lesson 01 — Understanding Generative AI APIs

## Learning objectives

By the end of this lesson, you should be able to:
- Explain Generative AI in practical terms.
- Define an API and explain how applications communicate through it.
- Describe what a Generative AI API does.
- Distinguish an AI model, an API, an application and an SDK.
- Trace a basic request and response through a ShopSphere application.
- Identify the main components of a typical API interaction.

## 1. What is Generative AI?

Generative Artificial Intelligence is a class of AI systems that can produce new content based on patterns learned during training.

Depending on the model and its capabilities, generated content can include:
- Text: answers, summaries, emails and explanations.
- Images: illustrations and product concepts.
- Audio: speech and transcription.
- Code: functions, scripts and explanations.
- Structured outputs: JSON, extracted fields and classifications.

For example, a ShopSphere customer might ask:

> I ordered a laptop last week. Can you explain the return policy?

A Generative AI model can interpret the question and generate a natural-language response. However, the model does not automatically know the customer's actual order or ShopSphere's current return policy. The application must provide relevant, authorised information to the model.

**Key distinction:** Generating language is not the same as retrieving live business data or executing a business transaction.

## 2. What is an API?

API stands for **Application Programming Interface**.

An API is a defined interface through which one software system can request information or an action from another software system.

A simple analogy is a restaurant:
- The customer makes a request.
- The waiter carries the request to the kitchen.
- The kitchen prepares the order.
- The waiter returns the result.

The waiter is analogous to the API interface: it provides an agreed way to communicate without requiring the customer to know how the kitchen works internally.

In software:
1. A client application sends a request.
2. The receiving service validates and processes it.
3. The service returns a response.
4. The client application handles the response.

An API is a contract. It defines such things as what requests are accepted, what information must be supplied, what responses may be returned and how errors are communicated.

## 3. What is a Generative AI API?

A Generative AI API allows an application to send input to a Generative AI model or model-serving platform and receive generated output.

For a text-generation use case, a simplified interaction is:

```text
ShopSphere application
        |
        |  Request: instructions + customer question
        v
Generative AI API
        |
        v
AI model processes the input
        |
        v
Generative AI API
        |
        |  Response: generated answer
        v
ShopSphere application
        |
        v
Customer sees the answer
```

The application typically controls the surrounding workflow: collecting user input, checking permissions, retrieving relevant business information, calling the API, handling the response and presenting it to the user.

The API is the communication interface; the model is the system generating the output.

## 4. Model, API, application and SDK — do not confuse them

| Term | Meaning | ShopSphere example |
|---|---|---|
| Model | The trained AI system that processes input and generates output | A text-generation model |
| API | The interface used to communicate with a model service | The endpoint accepting a generation request |
| Application | The software implementing the business workflow | ShopSphere customer-support assistant |
| SDK | A software development kit that makes it easier to call an API from a programming language | A provider's Python library |

An SDK is usually a convenience layer over API communication. It does not mean the model itself is installed in the application.

## 5. API versus a user interface

A user interface (UI) is designed for a person to interact with software, such as a website, mobile application or chat screen.

An API is designed for software systems to communicate with other software systems.

| User interface | API |
|---|---|
| Usually used directly by a person | Usually called by software |
| Has screens, buttons and forms | Has defined request and response formats |
| User types into a chat box | Application sends structured data |
| Displays a response to a person | Returns data to the calling application |

When a person uses an AI chat website, they are using an application with a UI. That application may communicate with an AI service through an API behind the scenes.

Using an AI website manually is not the same as integrating an AI API into your own product.

## 6. Anatomy of a basic API interaction

Consider a simplified ShopSphere request to generate a product description.

### A. Client

The client is the application or service initiating the API call. In this example, it is ShopSphere's product-content service.

### B. Endpoint

An endpoint is a specific API address representing an operation or resource. The exact endpoint and URL depend on the provider and API version.

### C. HTTP method

HTTP methods communicate the kind of operation being requested. Common methods include:
- GET: retrieve a resource.
- POST: submit data or request processing.
- PUT: replace a resource.
- PATCH: partially update a resource.
- DELETE: delete a resource.

AI generation requests commonly use POST because the application sends input data for processing. The exact method depends on the API contract.

### D. Headers

Headers carry metadata about the request. They may specify:
- Authentication credentials.
- Content type, such as JSON.
- The format expected in the response.
- Other provider-specific options.

Never expose secret API keys in browser code, public repositories, screenshots or client-side logs. Keep secrets in an appropriately protected server-side secret store or environment configuration.

### E. Request body or payload

The request body contains the data being sent. A simplified conceptual payload might look like:

```json
{
  "model": "example-text-model",
  "instructions": "Write clear and factual product copy.",
  "input": "Wireless headphones, noise cancellation, 30-hour battery life."
}
```

This is illustrative JSON, not a provider-specific working request. Actual field names and supported options vary by API.

### F. Response

The service returns a response. It may include:
- Generated text or other output.
- A response identifier.
- Usage information such as token counts.
- Status or metadata.

The application should validate and handle the response before showing or using it. A successful HTTP response does not guarantee that the generated content is factually correct or suitable for the business purpose.

## 7. A complete ShopSphere example

Business requirement: help the product team draft descriptions for new products.

A simplified workflow:

1. An authorised employee enters product attributes in the internal product-management system.
2. The application validates required fields.
3. The application constructs instructions and input from the approved product attributes.
4. The server sends a request to the Generative AI API.
5. The model generates a draft description.
6. The application checks the response and displays it for employee review.
7. The employee edits and approves the description before publication.

Important controls:
- Do not allow the model to invent product specifications.
- Treat generated text as a draft until reviewed or checked under an approved policy.
- Do not send confidential information unless the use is authorised and the provider arrangement permits it.
- Log operational metadata safely without unnecessarily storing sensitive prompts or customer data.

## 8. What an API does not guarantee

An API connection does not automatically guarantee:
- Accurate or truthful generated content.
- Correct business decisions.
- Access to ShopSphere's order or inventory databases.
- Permission to perform refunds or cancellations.
- Unlimited requests or unlimited throughput.
- Zero latency or zero cost.
- Privacy and compliance without appropriate design and contractual controls.

Those requirements must be addressed in the application architecture, provider configuration, security design, testing and operational processes.

## 9. Connection to the Technology Delivery Lifecycle (TDLC)

| TDLC stage | Questions for a Generative AI API integration |
|---|---|
| Requirements | What user problem should generation solve? What must it never do? |
| Data analysis | What approved information may be sent? Is it sensitive or personal? |
| Solution design | Which application component calls the API? How are secrets protected? |
| Development | How are requests constructed and responses parsed? |
| Testing | How will correctness, safety, errors, latency and cost be tested? |
| Deployment | How will configuration, credentials and versions be managed? |
| Operations | How will failures, usage, quality, cost and changes be monitored? |

## 10. Key takeaways

1. Generative AI creates new content based on patterns learned during training.
2. An API is a defined contract for software-to-software communication.
3. A Generative AI API lets an application send input to a model service and receive generated output.
4. The model, API, application and SDK are different things.
5. A UI is for human interaction; an API is for programmatic interaction.
6. The application remains responsible for permissions, business rules, validation, safety and workflow.
7. API success does not mean the generated answer is correct.

## 11. Knowledge check

Try answering these without looking back at the lesson.

1. What does API stand for, and what problem does an API solve?
2. Explain the difference between a model and an API.
3. Is a chat website itself an API? Explain the distinction between its UI and the API it may call.
4. In the ShopSphere product-description example, which component sends the request and which component generates the content?
5. Name three pieces of information or metadata that may be part of an API request.
6. Why should an API key not be placed in public browser-side code?
7. Does receiving a successful API response prove that the generated product description is accurate? Why not?

### Reflection

In your own words, explain how ShopSphere could use a Generative AI API to draft a product description while keeping an employee in control of publication.

**Next lesson:** The anatomy of a Generative AI API request and response — messages, instructions, input, output and tokens.
