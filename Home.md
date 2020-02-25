Welcome to the EventCentricKnowledgeGraph wiki!
# Outline of the Integration architecture

## Diagram based on MVC
```mermaid
graph TD;
  sparql_query-->integrated_model;
  integrated_model-->event_kg;
  integrated_model-->event_preprocess;
  event_preprocess--event-->event_registry_event;
  event_preprocess--event-->event_registry_article;
  event_kg--mapping-->event_kg_result;
  event_kg--entities-->event_registry_event
  event_kg--entities-->event_registry_article
  event_registry_event--mapping-->event_registry_event_result;
  event_registry_article--mapping-->event_registry_article_result;
  event_registry_event_result-->final_result;
event_registry_article_result-->final_result;
event_kg_result-->final_result;
final_result-->generate_csv;
final_result-->generate_html;

```