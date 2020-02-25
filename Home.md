Welcome to the EventCentricKnowledgeGraph wiki!
# Outline of the Integration architecture

## Diagram based on MVC
```mermaid
graph TD;
  SPARQL Query-->integrated_model;
  integrated_model-->event_kg;
  integrated_model-->event_preprocess;
  event_preprocess-->event_registry_event;
  event_preprocess-->event_registry_article;
  event_kg-->final_result;
  event_registry_event-->final_result;
  event_registry_article-->final_result;

```