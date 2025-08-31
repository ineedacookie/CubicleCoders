# CubicleCoders Setup Guide

## 🚀 Quick Start

### Prerequisites
- **Python 3.10+** (recommended 3.11 or 3.12)
- **Git** for version control
- **Docker Desktop** for code execution sandboxing
- **Redis Server** for message passing
- **8GB+ RAM** recommended for running multiple agent processes
- **Ollama** for local LLM inference (recommended)

### System Requirements

#### Minimum Requirements
- **OS**: Windows 10+, macOS 10.15+, or Linux (Ubuntu 20.04+)
- **RAM**: 4GB (8GB+ recommended)
- **Storage**: 5GB free space
- **CPU**: Dual-core processor (Quad-core+ recommended)

#### Recommended Requirements
- **RAM**: 16GB+ for optimal performance
- **CPU**: 8+ cores for running all agents simultaneously
- **GPU**: Not required but helpful for local LLM inference
- **SSD**: For faster agent memory database access

---

## 📦 Installation Steps

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/CubicleCoders.git
cd CubicleCoders
```

### 2. Set Up Python Environment
```bash
# Create virtual environment
python -m venv cubicle_env

# Activate virtual environment
# On Windows:
cubicle_env\Scripts\activate
# On macOS/Linux:
source cubicle_env/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Install and Start Redis
#### Windows (using Chocolatey)
```bash
choco install redis-64
redis-server
```

#### macOS (using Homebrew)
```bash
brew install redis
brew services start redis
```

#### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install redis-server
sudo systemctl start redis-server
sudo systemctl enable redis-server
```

#### Docker Alternative
```bash
docker run -d -p 6379:6379 --name cubicle-redis redis:alpine
```

### 4. Install Docker Desktop
- Download from [docker.com](https://www.docker.com/products/docker-desktop)
- Follow installation instructions for your OS
- Ensure Docker is running before starting CubicleCoders

### 5. Configure Environment Variables
```bash
# Copy example environment file
cp .env.example .env

# Edit .env file with your settings
# Required variables:
OLLAMA_HOST=http://localhost:11434
OLLAMA_MODEL=llama3.1:8b
REDIS_HOST=localhost
REDIS_PORT=6379
WORKSPACE_PATH=./workspace
LOG_LEVEL=INFO
```

### 6. Initialize the System
```bash
# Create necessary directories
python scripts/setup_workspace.py

# Initialize agent personas and configurations
python scripts/init_agents.py

# Test the installation
python scripts/health_check.py
```

---

## 🔧 Configuration Options

### Environment Variables
```bash
# Core System
CUBICLE_HOME=./                    # Project root directory
WORKSPACE_PATH=./workspace         # Where contract repositories are stored
LOG_LEVEL=INFO                     # DEBUG, INFO, WARNING, ERROR
DEBUG_MODE=false                   # Enable detailed debugging

# AI/LLM Configuration
LLM_PROVIDER=ollama               # ollama, openai, anthropic
OLLAMA_HOST=http://localhost:11434 # Local LLM host (primary)
OLLAMA_MODEL=llama3.1:8b          # Default model for agents
OPENAI_API_KEY=your_key_here      # OpenAI API access (optional fallback)

# Redis Configuration
REDIS_HOST=localhost              # Redis server host
REDIS_PORT=6379                   # Redis server port
REDIS_PASSWORD=                   # Redis password (if required)
REDIS_DB=0                        # Redis database number

# Docker Configuration
DOCKER_HOST=unix:///var/run/docker.sock  # Docker daemon socket
CODE_EXECUTION_TIMEOUT=300        # Max execution time (seconds)
CONTAINER_MEMORY_LIMIT=1g         # Memory limit per container
CONTAINER_CPU_LIMIT=1.0           # CPU limit per container

# UI Configuration
WINDOW_WIDTH=1200                 # Initial window width
WINDOW_HEIGHT=800                 # Initial window height
ANIMATION_SPEED=1.0               # Animation speed multiplier
PIXEL_SCALE=2                     # Pixel art scaling factor

# Agent Configuration
MAX_AGENTS=11                     # Maximum number of agents (including customer)
AGENT_MEMORY_LIMIT=1000          # Max memories per agent
SKILL_DECAY_RATE=0.001           # Daily skill decay rate
RELATIONSHIP_DECAY_RATE=0.005    # Relationship strength decay

# Economic System
STARTING_BUDGET=10000            # Company starting funds
BASE_AGENT_SALARY=1000           # Monthly salary per agent
CONTRACT_SUCCESS_BONUS=500       # Bonus for successful completion
FAILURE_PENALTY=200              # Penalty for failed contracts
```

### Agent Persona Customization
Edit files in `agents/personas/` to customize agent personalities:

```yaml
# Example: agents/personas/alice_senior_backend.yaml
name: "Alice Rodriguez"
role: "Senior Backend Engineer"
rank: "Senior"
years_experience: 12

personality:
  traits: ["analytical", "mentoring", "detail-oriented"]
  communication_style: "structured and educational"
  frustration_threshold: 85
  
skills:
  python: 0.95
  system_design: 0.90
  databases: 0.85
  # ... more skills

memory_config:
  max_memories: 1500
  importance_threshold: 0.3
  decay_rate: 0.001
```

---

## 🐳 Docker Setup for Code Execution

### Build Custom Images
```bash
# Build Python execution environment
cd runner/images
docker build -f python.Dockerfile -t cubiclecoders-python:latest .

# Build JavaScript execution environment (optional)
docker build -f javascript.Dockerfile -t cubiclecoders-js:latest .

# Build general-purpose environment
docker build -f general.Dockerfile -t cubiclecoders-general:latest .
```

### Test Docker Integration
```bash
# Test Python environment
docker run --rm cubiclecoders-python:latest python -c "print('Hello from CubicleCoders!')"

# Test container security
python scripts/test_docker_security.py
```

---

## 🧪 Testing the Installation

### Health Check Script
```bash
python scripts/health_check.py
```

This will verify:
- ✅ Python environment and dependencies
- ✅ Redis connectivity
- ✅ Docker availability
- ✅ Agent persona configurations
- ✅ Workspace directory structure
- ✅ API key validity (if provided)

### Manual Testing
```bash
# Test Redis connection
python -c "import redis; r=redis.Redis(); print('Redis:', r.ping())"

# Test Docker connection
python -c "import docker; c=docker.from_env(); print('Docker:', c.ping())"

# Test AI provider
python scripts/test_llm_connection.py
```

---

## 🚀 Starting the Application

### Method 1: All-in-One Launcher
```bash
python main.py
```

### Method 2: Manual Process Management
```bash
# Terminal 1: Start supervisor
python supervisor/main.py

# Terminal 2: Start UI
python ui/main_window.py

# Terminals 3-13: Start individual agents
python agents/agent.py agents/personas/alice_senior_backend.yaml
python agents/agent.py agents/personas/bob_customer_rep.yaml
# ... etc
```

### Method 3: Docker Compose (Recommended for Production)
```bash
docker-compose up -d
```

---

## 🔍 Troubleshooting

### Common Issues

#### Redis Connection Failed
```bash
# Check if Redis is running
redis-cli ping

# If not running, start Redis
# Windows: redis-server
# macOS: brew services start redis
# Linux: sudo systemctl start redis-server
```

#### Docker Permission Denied
```bash
# Linux: Add user to docker group
sudo usermod -aG docker $USER
# Then logout and login again

# Windows/macOS: Ensure Docker Desktop is running
```

#### Ollama Connection Errors
- Verify Ollama is running: `ollama serve`
- Check model is installed: `ollama list`
- Ensure correct host/port in `.env` file
- Test with: `python scripts/test_llm_connection.py`

#### Agent Processes Won't Start
```bash
# Check for port conflicts
netstat -an | grep 6379  # Redis should be here
ps aux | grep python     # Look for hung processes

# Clear Redis cache
redis-cli FLUSHALL

# Reset agent memories
rm -rf data/agent_memories/*
python scripts/init_agents.py
```

#### UI Won't Display
- Ensure you're in a graphical environment (not headless server)
- Check PySide6 installation: `python -c "import PySide6; print('OK')"`
- Try with different Qt backend: `export QT_QPA_PLATFORM=xcb` (Linux)

### Performance Issues

#### High Memory Usage
- Reduce `MAX_AGENTS` in `.env`
- Decrease `AGENT_MEMORY_LIMIT`
- Close unnecessary applications

#### Slow Response Times
- Ensure Redis is running locally (not remote)
- Check Docker resource limits
- Consider using local LLM instead of API calls
- Monitor with: `python scripts/performance_monitor.py`

---

## 🔧 Advanced Configuration

### Ollama Setup (Primary LLM Provider)
```bash
# Install Ollama
# Windows: Download from https://ollama.ai/download/windows
# macOS: Download from https://ollama.ai/download/mac
# Linux:
curl -fsSL https://ollama.ai/install.sh | sh

# Start Ollama service
ollama serve

# Download recommended model (in another terminal)
ollama pull llama3.1:8b

# Alternative models you can try:
# ollama pull llama3.1:70b    # Larger, more capable but slower
# ollama pull codellama:7b    # Code-focused model
# ollama pull mistral:7b      # Fast and efficient

# Verify installation
ollama list
```

### Development Mode Setup
```bash
# Enable debug mode
export DEBUG_MODE=true
export LOG_LEVEL=DEBUG

# Install development dependencies
pip install -r requirements-dev.txt

# Enable hot reloading
export WATCHDOG_ENABLED=true

# Start with development flags
python main.py --debug --hot-reload
```

### Production Deployment
```bash
# Use production environment
cp .env.production .env

# Build optimized containers
docker-compose -f docker-compose.prod.yml build

# Deploy with monitoring
docker-compose -f docker-compose.prod.yml up -d

# Set up log aggregation
docker-compose -f docker-compose.logging.yml up -d
```

---

## 📚 Next Steps

1. **Read the Architecture Documentation**: `TECHNICAL_ARCHITECTURE.md`
2. **Review Agent Personas**: `AGENT_PERSONAS.md`
3. **Check the Development Roadmap**: `DEVELOPMENT_ROADMAP.md`
4. **Create Your First Contract**: Use the UI to add a simple project
5. **Monitor Agent Behavior**: Watch the office simulation and agent interactions
6. **Customize Personas**: Modify agent configurations to suit your preferences

For support and questions, check the troubleshooting section above or refer to the project documentation.
