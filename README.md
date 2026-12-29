# Alexey Sablin

**Senior Java Backend Engineer** · [LinkedIn](https://www.linkedin.com/in/alexsablin)

I build and modernize enterprise backend systems with Java and Spring Boot. My professional work has included moving functionality from a large legacy application into microservices, designing REST APIs and PostgreSQL schemas, and introducing event-driven integration with IBM MQ.

I also work with development environments on AWS and Jenkins delivery pipelines. I use AI coding tools every day for implementation, refactoring, testing, and code review, and I review and test the resulting changes myself.

In my personal projects, I integrate language models into Java backends and run one of these applications on AWS. I'm interested in what a backend should do when a model is slow, unavailable, or wrong.

## Personal projects

Both backends use Java 21 and Spring Boot.

### [Job Agent AI](https://github.com/AlexS968/job-agent)

A job search application I built for my own use and run on AWS. It collects job postings, screens them against explicit rules, and compares their requirements with my skills. Claude extracts the requirements, and Java checks the supporting quotes. The model's output does not affect ranking or exclusion.

- Scheduled processing with Amazon ECS, SQS, and Aurora PostgreSQL
- Infrastructure in Terraform and automated releases with GitHub Actions
- Spending limits for model calls and a [published model comparison](https://github.com/AlexS968/job-agent/blob/main/docs/MODEL_COMPARISON_REPORT.md)
- A separate [React frontend](https://github.com/AlexS968/job-agent-frontend)

### [Dev Assistant AI](https://github.com/AlexS968/dev-assist-ai)

An incident analysis backend that runs locally. It searches technical runbooks and asks an OpenAI or local Ollama model for likely causes and next steps. The response shows which sources the model cited, or says that no relevant document was found.

- Retrieval-augmented generation (RAG) with Spring AI, PostgreSQL, and pgvector
- Java validation of model output and source IDs, with one retry for invalid answers
- Document uploads that can resume after an embedding failure
- 500+ automated tests in CI and a [local REST demo](https://github.com/AlexS968/dev-assist-ai/blob/main/requests/demo.http)

Each project README explains how I used AI coding tools and which engineering decisions I made.
