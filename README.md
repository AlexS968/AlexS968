# Alexey Sablin

**Senior Java Backend Engineer** · [LinkedIn](https://www.linkedin.com/in/alexsablin)

I build and modernize enterprise backend systems with Java and Spring Boot. My professional work has included moving parts of a large legacy application into microservices, designing REST APIs and PostgreSQL schemas, and introducing event-driven integration with IBM MQ. I also work with AWS development environments and Jenkins delivery pipelines.

I use AI coding tools daily for implementation, refactoring, testing, and code review. I inspect and test the resulting changes myself.

## Personal projects

I'm interested in what a backend should do when a model is slow, unavailable, or wrong. Both backends use Java 21 and Spring Boot.

### [Job Agent AI](https://github.com/AlexS968/job-agent)

I built this application for my own use and run it on AWS. It collects job postings, screens them against explicit rules, and compares the requirements with my skills.

Claude extracts requirements, and Java checks the supporting quotes against the posting. I can read each suggestion alongside the employer's wording. The model's suggestions have no effect on ranking or exclusion.

- Scheduled processing with Amazon ECS, SQS, and Aurora PostgreSQL
- Infrastructure in Terraform and automated releases with GitHub Actions
- Spending limits for model calls and a [comparison of Claude and a local Qwen3 model](https://github.com/AlexS968/job-agent/blob/main/docs/MODEL_COMPARISON_REPORT.md)
- A separate [React frontend](https://github.com/AlexS968/job-agent-frontend)

### [Dev Assistant AI](https://github.com/AlexS968/dev-assist-ai)

This incident analysis backend runs locally. It searches a service's runbooks and asks an OpenAI model or a local model served by Ollama for likely causes and next steps. The response includes the retrieval status and any sources the model cited.

Java checks each citation against the source IDs supplied to the model. A valid citation alone can't tell me whether the diagnosis is correct.

- Retrieval-augmented generation (RAG) with Spring AI, PostgreSQL, and pgvector
- One additional generation attempt if the response fails conversion or validation
- Re-uploading the same document resumes unfinished embedding work after a failure
- 500+ automated tests in CI without live model calls · [Local REST demo](https://github.com/AlexS968/dev-assist-ai/blob/main/requests/demo.http)

How I build with AI · [Job Agent AI](https://github.com/AlexS968/job-agent#how-i-build-with-ai) · [Dev Assistant AI](https://github.com/AlexS968/dev-assist-ai#how-i-build-with-ai)
