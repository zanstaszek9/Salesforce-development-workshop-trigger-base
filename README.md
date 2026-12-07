# Salesforce Development Workshop - Trigger Base

Bazowy projekt Salesforce DX zawierający lekki `TriggerHandler` oraz pusty szkielet `ContactTriggerHandler`.

## Deploy to Salesforce

<a href="https://githubsfdeploy.herokuapp.com?owner=zanstaszek9&repo=Salesforce-development-workshop-trigger-base&ref=main">
  <img alt="Deploy to Salesforce"
       src="https://raw.githubusercontent.com/afawcett/githubsfdeploy/master/deploy.png">
</a>

## Zawartość

- `TriggerHandler` — bazowa klasa wirtualna do obsługi kontekstów triggerów
- `TriggerHandlerTest` — testy jednostkowe dla `TriggerHandler`
- `ContactTrigger` — trigger na obiekcie `Contact` delegujący wykonanie do `ContactTriggerHandler`
- `ContactTriggerHandler` — pusta klasa dziedzicząca po `TriggerHandler`
- `ContactTriggerHandlerTest` — pusta klasa testowa dla `ContactTriggerHandler`

## Deploy przez Salesforce CLI

```bash
sf project deploy start --source-dir force-app
```
