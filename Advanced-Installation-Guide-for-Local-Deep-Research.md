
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

## Docker Installation (Recommended)

### Basic Setup

The following commands will install and run Local Deep Research with all necessary components:

```bash
# Create a Docker network for container communication
docker network create ldr-network

# Step 1: Pull and run SearXNG
docker pull searxng/searxng
docker run -d -p 8080:8080 --name searxng --network ldr-network searxng/searxng

# Step 2: Pull and run Ollama
docker pull ollama/ollama
docker run -d -p 11434:11434 --name ollama --network ldr-network ollama/ollama

# Step 3: Pull a model in Ollama (wait for Ollama to start first)
sleep 5
docker exec -it ollama ollama pull gemma3:12b

# Step 4: Pull and run Local Deep Research with correct network configuration
docker pull localdeepresearch/local-deep-research
docker run -d -p 5000:5000 --name local-deep-research --network ldr-network \
  -e LDR_LLM_OLLAMA_URL=http://ollama:11434 \
  -e LDR_SEARCH_ENGINE_WEB_SEARXNG_INSTANCE_URL=http://searxng:8080 \
  localdeepresearch/local-deep-research

# Add restart policy to all containers
docker update --restart unless-stopped searxng ollama local-deep-research
```

Access the web interface at http://localhost:5000

### Advanced Docker Configuration

For persistent data storage:

```bash
# Create volumes for persistent data
docker volume create ldr-data
docker volume create ollama-data
docker volume create searxng-data

# Run containers with volume mounts
docker run -d -p 11434:11434 --name ollama --network ldr-network \
  -v ollama-data:/root/.ollama \
  ollama/ollama

docker run -d -p 8080:8080 --name searxng --network ldr-network \
  -v searxng-data:/etc/searxng \
  searxng/searxng

docker run -d -p 5000:5000 --name local-deep-research --network ldr-network \
  -v ldr-data:/root/.config/local-deep-research \
  -e LDR_LLM_OLLAMA_URL=http://ollama:11434 \
  -e LDR_SEARCH_ENGINE_WEB_SEARXNG_INSTANCE_URL=http://searxng:8080 \
  localdeepresearch/local-deep-research
```

### Container Communication

A critical aspect of the Docker setup is ensuring containers can communicate with each other. There are three main approaches:

1. **Docker Network (Recommended)**: Create a custom network and add all containers to it
   ```bash
   docker network create ldr-network
   docker run --network ldr-network ...
   ```

2. **Host Network Mode**: Use the host's network directly (less isolation, simpler setup)
   ```bash
   docker run --network host ...
   ```

3. **Container Links**: Legacy approach, not recommended for new deployments
   ```bash
   docker run --link ollama:ollama ...
   ```

When containers are on the same Docker network, they can reach each other using the container name as hostname.

### GPU Acceleration

To enable GPU acceleration for Ollama:

```bash
# For NVIDIA GPUs
docker run -d -p 11434:11434 --name ollama --network ldr-network \
  --gpus all \
  -v ollama-data:/root/.ollama \
  ollama/ollama

# For AMD GPUs with ROCm
docker run -d -p 11434:11434 --name ollama --network ldr-network \
  --device=/dev/kfd --device=/dev/dri \
  -v ollama-data:/root/.ollama \
  ollama/ollama
```

## Docker Compose Setup

For a complete setup with a single command, create a file named `docker-compose.yml`:

```yaml
version: '3'
services:
  local-deep-research:
    image: localdeepresearch/local-deep-research:latest
    ports:
      - "5000:5000"
    environment:
      - LDR_LLM_OLLAMA_URL=http://ollama:11434
      - LDR_SEARCH_ENGINE_WEB_SEARXNG_INSTANCE_URL=http://searxng:8080
    volumes:
      - ldr-data:/root/.config/local-deep-research
    depends_on:
      - ollama
      - searxng
    restart: unless-stopped

  ollama:
    image: ollama/ollama:latest
    volumes:
      - ollama-data:/root/.ollama
    ports:
      - "11434:11434"
    # Uncomment for GPU support
    # deploy:
    #   resources:
    #     reservations:
    #       devices:
    #         - driver: nvidia
    #           count: all
    #           capabilities: [gpu]
    restart: unless-stopped

  searxng:
    image: searxng/searxng:latest
    ports:
      - "8080:8080"
    volumes:
      - searxng-data:/etc/searxng
    restart: unless-stopped

volumes:
  ldr-data:
  ollama-data:
  searxng-data:
```

Run with:

```bash
docker-compose up -d
```

After starting up, pull a model into Ollama:

```bash
docker exec -it ollama ollama pull gemma3:12b
```

## Manual Installation

### Prerequisites

- Python 3.10 or newer
- pip (Python package manager)
- Git (optional, for cloning the repository)
- Disk space:
  - 100MB for Local Deep Research
  - 1-2GB for SearXNG
  - 5-15GB for Ollama models

### Installation Steps

1. Install Local Deep Research package:

```bash
pip install local-deep-research
```

2. Install and run SearXNG (optional but recommended):
```bash
docker pull searxng/searxng
docker run -d -p 8080:8080 --name searxng searxng/searxng
```

3. Install and set up Ollama:
```bash
# Download from https://ollama.ai
# After installation, pull your preferred model:
ollama pull gemma3:12b
```

4. Run Local Deep Research:
```bash
python -m local_deep_research.web.app
```

## Configuration Options

### Environment Variables

Key environment variables for configuration:

```bash
# LLM Settings
LDR_LLM_PROVIDER=ollama                 # Options: ollama, openai, anthropic, etc.
LDR_LLM_MODEL=gemma3:12b                # Model name to use
LDR_LLM_TEMPERATURE=0.7                 # Temperature (0.0-1.0)
LDR_LLM_OLLAMA_URL=http://localhost:11434  # Ollama API endpoint

# Search Settings
LDR_SEARCH_TOOL=auto                    # Default search engine to use
LDR_SEARCH_MAX_RESULTS=50               # Maximum search results to retrieve
LDR_SEARCH_SNIPPETS_ONLY=true           # Whether to retrieve full content

# API Keys (for cloud services)
LDR_LLM_ANTHROPIC_API_KEY=sk-ant-xxxx   # Anthropic API key
LDR_LLM_OPENAI_API_KEY=sk-xxxx          # OpenAI API key
```

### LLM Configuration

Local Deep Research supports multiple LLM providers:

1. **Ollama** (Local): 
   ```
   LDR_LLM_PROVIDER=ollama
   LDR_LLM_MODEL=gemma3:12b  # or other supported models
   LDR_LLM_OLLAMA_URL=http://localhost:11434
   ```

2. **OpenAI** (Cloud):
   ```
   LDR_LLM_PROVIDER=openai
   LDR_LLM_MODEL=gpt-4o
   LDR_LLM_OPENAI_API_KEY=sk-xxxx
   ```

3. **Anthropic** (Cloud):
   ```
   LDR_LLM_PROVIDER=anthropic
   LDR_LLM_MODEL=claude-3-opus-20240229
   LDR_LLM_ANTHROPIC_API_KEY=sk-ant-xxxx
   ```

### Search Engine Configuration

Configure specific search engines:

```bash
# SearXNG Configuration
LDR_SEARCH_ENGINE_WEB_SEARXNG_INSTANCE_URL=http://localhost:8080
LDR_SEARCH_ENGINE_WEB_SEARXNG_DEFAULT_PARAMS_DELAY_BETWEEN_REQUESTS=0.5

# Brave Search (API key required)
LDR_SEARCH_ENGINE_WEB_BRAVE_API_KEY=your-api-key

# Enable/disable engines in auto search mode
LDR_SEARCH_ENGINE_WEB_WIKIPEDIA_USE_IN_AUTO_SEARCH=true
LDR_SEARCH_ENGINE_WEB_ARXIV_USE_IN_AUTO_SEARCH=true
```

## Common Issues & Troubleshooting

### Ollama Connection Failures

**Issue**: Local Deep Research can't connect to Ollama
**Solutions**:

1. **Check Ollama is running**:
   ```bash
   curl http://localhost:11434/api/tags
   ```

2. **Correct URL configuration** (most common issue):
   - For Docker setups, ensure the correct internal hostname is used:
     ```
     LDR_LLM_OLLAMA_URL=http://ollama:11434
     ```
   - For host network mode or manual installations:
     ```
     LDR_LLM_OLLAMA_URL=http://localhost:11434
     ```

3. **Check Docker network**:
   ```bash
   docker network inspect ldr-network
   ```
   Ensure all containers are on the same network.

4. **Check Ollama logs**:
   ```bash
   docker logs ollama
   ```

### SearXNG Issues

**Issue**: SearXNG not found or search results empty
**Solutions**:

1. **Verify SearXNG is running**:
   ```bash
   curl http://localhost:8080
   ```

2. **Set correct URL**:
   ```
   LDR_SEARCH_ENGINE_WEB_SEARXNG_INSTANCE_URL=http://searxng:8080
   ```
   (For Docker) or `http://localhost:8080` (non-Docker)

3. **Increase delay between requests** if rate limited:
   ```
   LDR_SEARCH_ENGINE_WEB_SEARXNG_DEFAULT_PARAMS_DELAY_BETWEEN_REQUESTS=1.0
   ```

### Web Interface Problems

**Issue**: Web interface not accessible
**Solutions**:

1. **Check it's running**:
   ```bash
   docker logs local-deep-research
   ```

2. **Verify port binding**:
   ```bash
   docker port local-deep-research
   ```
   Should show `5000/tcp -> 0.0.0.0:5000`

3. **Check firewall settings** if accessing remotely

## Advanced Features

### Document Search Configuration

To set up local document search:

1. Create document directories:
   ```bash
   mkdir -p ~/documents/research_papers
   mkdir -p ~/documents/personal_notes
   ```

2. Mount these directories to the Docker container:
   ```bash
   docker run -d -p 5000:5000 --name local-deep-research --network ldr-network \
     -v ~/documents:/docs \
     -e LDR_SEARCH_ENGINE_LOCAL_RESEARCH_PAPERS_PATHS='["/docs/research_papers"]' \
     -e LDR_SEARCH_ENGINE_LOCAL_PERSONAL_NOTES_PATHS='["/docs/personal_notes"]' \
     localdeepresearch/local-deep-research
   ```

3. Access the Settings page in the web interface and reindex your collections

### Custom Model Setup

For specialized use cases or improved performance:

1. **Quantized models** (better performance on limited hardware):
   ```bash
   ollama pull gemma3:12b-q4_K_M
   ```

2. **Model-specific configurations**:
   ```bash
   LDR_LLM_MAX_TOKENS=8192
   LDR_LLM_TEMPERATURE=0.5
   ```

3. **Alternative local providers**:
   ```bash
   # LM Studio
   LDR_LLM_PROVIDER=lmstudio
   LDR_LLM_LMSTUDIO_URL=http://localhost:1234
   
   # LlamaCpp
   LDR_LLM_PROVIDER=llamacpp
   LDR_LLM_LLAMACPP_MODEL_PATH=/path/to/model.gguf
   ```