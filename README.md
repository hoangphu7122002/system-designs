# System designs

Architecture diagrams of projects whose code is private.

## GMCO — web platform on AWS

Serverless web platform for a meditation community: React apps on CloudFront + S3, API Gateway HTTP to FastAPI functions, Supabase Postgres and Auth, campaign email through SQS and SES, scheduled jobs on EventBridge, Terraform + SAM delivery for dev and prod.

![GMCO architecture](gmco/gmco-architecture.png)

## Landingly — design search over real landing pages

SvelteKit on EC2 (Docker Compose), semantic search with OpenAI embeddings and pgvector on Supabase, images through Cloudinary, offline Python pipelines that crawl, label and embed landing-page sections.

![Landingly architecture](landingly/landingly-architecture.png)
