# BAI-001 - OK Car Lombok Transport

This project is the first B-AI development sample.

## Goal

Generate and publish a Lombok transport landing page inspired by:

https://www.okcarlomboktransport.com/

## Local Preview

```bash
curl -H 'Host: okcar.sites.b-ai.local' http://127.0.0.1/
```

## Mock API

```bash
curl -H 'Host: mock-api.b-ai.local' http://127.0.0.1/api/collections/vehicles/records
```

For browser access, configure wildcard local DNS for:

```text
*.sites.b-ai.local -> 127.0.0.1
```

## Published Artifact

```text
MinIO bucket: b-ai-web
HTML object:  projects/BAI-001/index.html
Metadata:     projects/BAI-001/project.json
```
