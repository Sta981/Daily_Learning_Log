# Daily Learning Log

One AI engineering concept a day, from my 160-concepts plan (Backend, LLM, RAG, AI Agents, Evals, AI System Design, AI Security, Deployment).

## 2026-12-31 — Day 1: Why deployment matters

A model that crashes in production teaches nothing. SuperiorInsight taught me this the hard way: a small FAISS index (~17.7 MB) was never the problem — loading the embedding model locally with a heavy runtime was. Lesson: measure memory where the app actually runs, and prefer hosted embeddings or a lighter runtime on small instances.

## 2027-01-01 — Day 2: HTTP & REST

HTTP is how client and server talk on the web; REST is an API style built on resources and verbs — GET reads, POST creates, PUT/PATCH updates, DELETE removes. In a system like RestroIQ, that means thinking in resources (orders, menu items) instead of random action URLs, and returning honest status codes: 200/201 for success, 400 for a bad request, 401/403 for auth problems, 404 when something does not exist, 500 when the server itself fails. Clear resources plus correct status codes make an API predictable for whoever builds the frontend.
