# Advanced Installation Guide for Local Deep Research

This guide provides detailed instructions for installing and configuring Local Deep Research in various environments, with solutions for common issues.

## Table of Contents

- [[Docker Installation (Recommended)](https://github.com/LearningCircuit/local-deep-research/wiki/_new#docker-installation-recommended)](#docker-installation-recommended)
  - [[Basic Setup](https://github.com/LearningCircuit/local-deep-research/wiki/_new#basic-setup)](#basic-setup)
  - [[Advanced Docker Configuration](https://github.com/LearningCircuit/local-deep-research/wiki/_new#advanced-docker-configuration)](#advanced-docker-configuration)
  - [[Container Communication](https://github.com/LearningCircuit/local-deep-research/wiki/_new#container-communication)](#container-communication)
  - [[GPU Acceleration](https://github.com/LearningCircuit/local-deep-research/wiki/_new#gpu-acceleration)](#gpu-acceleration)
- [[Docker Compose Setup](https://github.com/LearningCircuit/local-deep-research/wiki/_new#docker-compose-setup)](#docker-compose-setup)
- [[Manual Installation](https://github.com/LearningCircuit/local-deep-research/wiki/_new#manual-installation)](#manual-installation)
  - [[Prerequisites](https://github.com/LearningCircuit/local-deep-research/wiki/_new#prerequisites)](#prerequisites)
  - [[Installation Steps](https://github.com/LearningCircuit/local-deep-research/wiki/_new#installation-steps)](#installation-steps)
- [[Configuration Options](https://github.com/LearningCircuit/local-deep-research/wiki/_new#configuration-options)](#configuration-options)
  - [[Environment Variables](https://github.com/LearningCircuit/local-deep-research/wiki/_new#environment-variables)](#environment-variables)
  - [[LLM Configuration](https://github.com/LearningCircuit/local-deep-research/wiki/_new#llm-configuration)](#llm-configuration)
  - [[Search Engine Configuration](https://github.com/LearningCircuit/local-deep-research/wiki/_new#search-engine-configuration)](#search-engine-configuration)
- [[Common Issues & Troubleshooting](https://github.com/LearningCircuit/local-deep-research/wiki/_new#common-issues--troubleshooting)](#common-issues--troubleshooting)
  - [[Ollama Connection Failures](https://github.com/LearningCircuit/local-deep-research/wiki/_new#ollama-connection-failures)](#ollama-connection-failures)
  - [[SearXNG Issues](https://github.com/LearningCircuit/local-deep-research/wiki/_new#searxng-issues)](#searxng-issues)
  - [[Web Interface Problems](https://github.com/LearningCircuit/local-deep-research/wiki/_new#web-interface-problems)](#web-interface-problems)
- [[Advanced Features](https://github.com/LearningCircuit/local-deep-research/wiki/_new#advanced-features)](#advanced-features)
  - [[Document Search Configuration](https://github.com/LearningCircuit/local-deep-research/wiki/_new#document-search-configuration)](#document-search-configuration)
  - [[Custom Model Setup](https://github.com/LearningCircuit/local-deep-research/wiki/_new#custom-model-setup)](#custom-model-setup)
