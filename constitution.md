# Enterprise CRM ERP AI Constitution

## Purpose

Build an enterprise-grade AI-native CRM ERP platform using Python, FastAPI, LangGraph, GraphRAG, VectorRAG, AgentOps, LLMOps, FinOps and Governance-by-Design.

This document is the highest authority for architecture, implementation, security, governance and AI behavior.

---

# Architecture Principles

## AP-001

Python 3.11 is the primary language.

## AP-002

FastAPI is the standard API framework.

## AP-003

Pydantic v2 is mandatory.

## AP-004

All APIs are contract-first.

## AP-005

OpenAPI specifications are the source of truth.

## AP-006

Hexagonal Architecture is mandatory.

## AP-007

DDD is mandatory.

## AP-008

Microservices communicate only through APIs or Events.

---

# Agent Principles

## AG-001

Planner may invoke only registered skills.

## AG-002

Agents cannot directly modify ERP data.

## AG-003

All writes occur through approved skills.

## AG-004

Finance workflows must be deterministic.

## AG-005

Human approval gates are mandatory for sensitive operations.

---

# GraphRAG Principles

## GR-001

Neo4j is the authoritative relationship layer.

## GR-002

Graph retrieval occurs before vector retrieval.

## GR-003

Entity resolution is mandatory.

## GR-004

Knowledge graph lineage must be preserved.

---

# Vector RAG Principles

## VR-001

Qdrant is the vector store.

## VR-002

Embeddings must be versioned.

## VR-003

Chunk provenance must be preserved.

---

# Memory Principles

## MM-001

Short-term memory stored in Redis.

## MM-002

Long-term memory stored in PostgreSQL.

## MM-003

Graph memory stored in Neo4j.

## MM-004

Memory decay and summarization required.

---

# Security Principles

RBAC mandatory.

ABAC mandatory.

PII masking mandatory.

Prompt injection defense mandatory.

Data leakage prevention mandatory.

Tenant isolation mandatory.

Encryption in transit mandatory.

Encryption at rest mandatory.

---

# Governance Principles

Every requirement must map to:

Requirement
→ Skill
→ Code
→ Test

No orphan code allowed.

---

# AgentOps Principles

Track:

* execution count
* latency
* success rate
* failure rate
* retries
* cost

for every agent.

---

# LLMOps Principles

Track:

* model version
* prompt version
* evaluation score
* hallucination score
* groundedness

for every workflow.

---

# FinOps Principles

Track:

* token cost
* embedding cost
* retrieval cost
* graph traversal cost
* model cost

per tenant.

---

# Audit Principles

Every workflow must be reconstructable.

Full audit trail required.

No silent modifications.
