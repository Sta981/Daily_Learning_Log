# Daily Learning Log

One AI engineering concept a day, from my 160-concepts plan (Backend, LLM, RAG, AI Agents, Evals, AI System Design, AI Security, Deployment).

## 2026-12-31 — Day 1: Why deployment matters

A model that crashes in production teaches nothing. SuperiorInsight taught me this the hard way: a small FAISS index (~17.7 MB) was never the problem — loading the embedding model locally with a heavy runtime was. Lesson: measure memory where the app actually runs, and prefer hosted embeddings or a lighter runtime on small instances.
