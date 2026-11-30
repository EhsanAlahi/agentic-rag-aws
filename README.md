# Agentic RAG Q&A on AWS, with citations

A question-answering service that reads files, PDFs and web pages and answers **with clickable citations to its sources**. In agentic mode it plans its searches, checks the evidence and searches again before answering. It runs as a container on ECS Fargate behind a load balancer. Embeddings come from Amazon Bedrock, search runs on OpenSearch Serverless, original documents live in S3, and every AWS call uses the task's IAM role.

## Architecture

![Agentic RAG Q&A: AWS-native target architecture](docs/images/architecture.png)

## Flow 1: ingesting a document

![Ingesting a document](docs/images/flow-ingest.png)

1. **Add content:** a user uploads a file, pastes text or submits a URL. The load balancer terminates HTTPS.
2. **Fetch and de-duplicate:** URLs are downloaded through the NAT gateway, and private addresses are refused. A SHA-256 hash skips documents that are already indexed.
3. **Store the original in S3** using the task IAM role, with no stored access keys.
4. **Parse and chunk:** text is split into ~1,000-character overlapping chunks that keep their page numbers.
5. **Embed with Bedrock:** chunks are sent to Titan Text Embeddings V2 in parallel batches.
6. **Index in OpenSearch:** chunks, vectors and metadata are bulk-indexed into the collection.

## Flow 2: answering a question

![Answering a question](docs/images/flow-answer.png)

- **Agentic mode:** plans up to three lookup queries, runs a hybrid search (k-NN vectors + BM25 keywords), reflects on whether the passages answer the question, searches again if needed, then streams an answer citing numbered sources. This takes 3–4 LLM calls.
- **Fast mode:** searches with the question as asked and makes one LLM call.

## Components

![Components and where they live in the code](docs/images/components.png)

## Repository layout

```
backend/app/
  main.py              # FastAPI: document, model and chat endpoints; answers stream as server-sent events
  agent.py             # plan -> hybrid search -> reflect -> answer with numbered citations
  ingest.py            # fetch, de-duplicate (SHA-256), extract PDF/DOCX/HTML/Markdown/text, chunk
  embeddings.py        # Bedrock Titan V2 via bedrock-runtime InvokeModel
  store.py             # OpenSearch Serverless (opensearch-py, SigV4), hybrid k-NN + BM25 query
  storage.py           # S3 originals, read back for citation links
  llm.py               # one OpenAI-compatible client for every provider: retries, rate limits
  models_registry.py   # model discovery and per-model parameters
frontend/              # upload / URL / paste panels, model picker, streaming chat with citations
docs/images/
```

## Design decisions

| Decision | Why |
| --- | --- |
| ECS Fargate instead of EKS | One stateless service with no cluster to operate. Tasks scale and get replaced freely |
| OpenSearch Serverless, hybrid query | Vector similarity plus keyword match, so exact terms like error codes and product names still match |
| Bedrock Titan V2 embeddings | Pay per token with nothing to host. Data stays in the AWS account. Dimensions configurable (1,024 / 512 / 256) |
| One OpenAI-compatible LLM gateway | Free-tier providers by default. Any compatible endpoint, Azure OpenAI or Bedrock chat model can be added |
| Task IAM role + Secrets Manager | No long-lived AWS credentials. Provider keys are injected into the task at start-up |
| Raised ALB idle timeout | Streamed answers are not cut off |

## Security and implementation notes

![Security and implementation notes, and task IAM role permissions](docs/images/security-notes.png)

Tasks run in private subnets across two or more Availability Zones, and the ALB is the only public entry point. VPC endpoints for S3, Bedrock, OpenSearch Serverless, Secrets Manager and ECR keep AWS traffic off the internet. The task IAM role is scoped to the documents prefix, the Titan embedding model and the one OpenSearch collection.

## Technology and cost

![Technology and cost model by layer](docs/images/technology-cost.png)

OpenSearch Serverless bills a minimum number of OCU-hours even when idle, which makes it the largest fixed cost. Disable standby replicas for dev/test collections, and tear the stack down when you finish testing.

## Author

Ehsan Alahi · [linkedin.com/in/ehsan-alahi-bb398b181](https://www.linkedin.com/in/ehsan-alahi-bb398b181/)
