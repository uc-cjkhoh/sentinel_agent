---
project-name: Sentinel Agent
description: A monitoring agent that warn users on critical application, modules or os status
author: cj_khoh
---

## Introduction
This is a guideline to assist on sentinel agent development, desire architecture and functionality.

## Project Overview
This project has two main feature: 
1. Critical Metrics Monitoring
    - Description: Capture any anomaly metric value from multi data sources:
        1. Database's Data
            - For instance, from data in ClickHouse, user may want to monitor on data's trending or anomaly data

        2. Zabbix   
            - Application performance metrics (Resource usage on application level)
            - OS performance (Resource usage on OS level)
            - TPS (Transaction Per Seconds) metrics 

2. AI Chatbot
    - Description: An self-hosted LLM model that explain happened warning or alert based on harness information saved to vector database (Qdrant)
    

## Tech Stack
1. Zabbix
    - Monitor OS, application performance and resource usage

2. RAG with LangChain & LangGraph
    - Embedding Model, `https://huggingface.co/Qwen/Qwen3-Embedding-4B`
    - Vector Store, `Qdrant`
    - LangGraph Checkpoint, `https://reference.langchain.com/python/langgraph/checkpoints`

3. FastAPI

4. llama.cpp if system has only CPU, vLLM for GPU

5. MariaDB 12.3 LTS

6. AI Agent
    - Python 3.14
    - Receiver: stay active to receive message from other components through webhooks / web requests 
    - Message Queue: accept any received messages by receiver, hold them and wait for worker to take over
    - Worker: process any received message, get data from databases, communicate with other components
 

## To-Do Before Implementation
- [ ] Investigate host machine's spec (10.168.50.40)