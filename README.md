# Retrieval-Augmented Generation (RAG) Chatbot

**Engineering Showcase | Meghana Gandhi**

A custom RAG chatbot demonstration exploring how external document retrieval can extend a language model's ability to answer questions beyond its pre-trained knowledge.

[View the recorded application comparison](https://meghnagandhi24.github.io/rag-chatbot-demo/)

## Engineering Objective

Compare responses to the same question in two configurations: a standalone language model and a retrieval-augmented language model.

## Architecture

The following conceptual diagram illustrates the two response-generation paths.

```mermaid
flowchart TD
    Q["User question"] --> B["Base LLM"]
    Q --> R["Document retrieval"]
    D["External documents"] --> R
    R --> C["Question + retrieved context"]
    C --> L["LLM"]
    B --> A["Baseline response"]
    L --> E["Retrieval-augmented response"]
```

**Engineering contribution:** Integrating external information retrieval with context augmentation and LLM response generation, then comparing the observed responses with a no-retrieval baseline.

## Application Demonstration

**Test question:** “What about August 26, 2026 flood in Nepal?”

| Without RAG | With RAG |
| --- | --- |
| Relies on pre-trained model knowledge. | Receives retrieved external document context. |
| Acknowledges its knowledge cutoff and gives general information. | Produces an event-specific response containing reported locations and details. |
| Cannot establish the requested event from its pre-trained knowledge alone. | Illustrates how retrieval can extend the information available during generation. |

| Without RAG — original chatbot output | With RAG — original chatbot output |
| :---: | :---: |
| [![Chatbot response without RAG](no-rag.jpg)](no-rag.jpg) | [![Chatbot response with RAG](with-rag.jpg)](with-rag.jpg) |

## Experimental Observations

- The baseline explicitly acknowledged its knowledge cutoff of March 2023.
- The retrieval-enabled response included specific reported locations, such as Rasuwa and Nuwakot districts and the Trishuli River.
- The example illustrates the effect of retrieved context on response specificity.

**Evaluation scope:** This is a qualitative, single-question demonstration.

## Business Applicability

The same architectural approach can support enterprise knowledge assistants, document-based question answering and information retrieval over changing reference material, subject to appropriate source validation and access controls.

## About This Repository

This repository is a public engineering showcase containing a recorded demonstration. It is not a downloadable or live chatbot backend. Private application implementation, prompts, datasets and credentials are not distributed here.

For a broader example of retrieval engineering, multimodal search, agent orchestration and MCP tool integration, see my [Multimodal RAG & Agentic Food Recommendation System](https://github.com/meghnagandhi24/Restaurant_Recommender_Public_Showcase).

[LinkedIn](https://linkedin.com/in/meghana-gandhi24) · [GitHub](https://github.com/meghnagandhi24)
