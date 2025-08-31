# Technical Architecture

## 🏗️ System Architecture Overview

CubicleCoders is built as a multi-process, event-driven system with the following core components:

```
┌─────────────────────────────────────────────────────────────┐
│                    CUBICLECODERS SYSTEM                    │
├─────────────────────────────────────────────────────────────┤
│  UI Layer (PySide6/PyQt)                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  2D Pixel Art Office                               │   │
│  │  - Agent Sprites & Animation                       │   │
│  │  - Chat Bubbles & Status Indicators               │   │
│  │  │  - Project Dashboard                            │   │
│  └─────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────┤
│  Message Bus (Redis Pub/Sub)                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Channels: agent.{name}.in, studio.out, project.*  │   │
│  └─────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────┤
│  Agent Processes (11 Total)                                │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐       │
│  │  Customer    │ │  Dev Agent   │ │  Manager     │       │
│  │  Agent       │ │  (x9)        │ │  Agent       │       │
│  └──────────────┘ └──────────────┘ └──────────────┘       │
├─────────────────────────────────────────────────────────────┤
│  Supervisor Process                                         │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  - Process Management                              │   │
│  │  - Contract Orchestration                          │   │
│  │  - Economic System                                 │   │
│  └─────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────┤
│  Code Execution Layer                                      │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Docker Runner                                     │   │
│  │  - Sandboxed Code Execution                        │   │
│  │  - Testing & Linting                               │   │
│  │  - Security Isolation                              │   │
│  └─────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────┤
│  Storage Layer                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Git Repos (per contract)                          │   │
│  │  SQLite DBs (agent memory)                         │   │
│  │  Configuration Files (YAML)                        │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## 🖥️ Desktop Application (UI Layer)

### Technology Stack
- **Framework**: PySide6/PyQt6 for cross-platform desktop application
- **Graphics**: QGraphicsView/QGraphicsScene for 2D pixel art rendering
- **Animation**: QPropertyAnimation for smooth sprite movement
- **Layout**: Tile-based office layout with collision detection

### UI Components
- **Office Floor Plan**: Grid-based layout with desks, meeting rooms, coffee areas
- **Agent Sprites**: Animated pixel art characters with walking animations
- **Status Indicators**: Real-time activity bubbles and progress bars
- **Project Dashboard**: Contract status, code metrics, financial information
- **Chat Interface**: Real-time message display and interaction

### Key Features
- **Real-time Updates**: Live synchronization with agent processes via Redis
- **Interactive Elements**: Click agents for details, view code, monitor progress
- **Visual Feedback**: Color-coded status indicators, animation states
- **Responsive Design**: Scalable UI that adapts to different screen sizes

## 🚌 Message Bus Architecture

### Redis Pub/Sub Channels
```yaml
Channels:
  # Individual agent inboxes
  agent.{name}.in: Direct messages to specific agents
  
  # Broadcast channels
  studio.out: General announcements and status updates
  project.{id}.dev: Development team collaboration
  project.{id}.ci: Continuous integration results
  
  # System channels
  supervisor.control: Process management commands
  ui.updates: UI state synchronization
  economy.events: Financial transactions and updates
```

### Message Schema
```json
{
  "type": "TASK|REVIEW|COMMENT|BUILD|RUN|STATUS|ECONOMIC",
  "contract_id": "string",
  "from": "agent_name|supervisor|runner|customer",
  "to": "channel_name",
  "thread_id": "conversation_identifier",
  "timestamp": "ISO_8601_datetime",
  "payload": {
    "text": "message_content",
    "files": ["file_paths"],
    "diff": "git_patch_content",
    "tests": ["test_specifications"],
    "metadata": {}
  },
  "priority": "low|medium|high|urgent",
  "requires_response": boolean,
  "deadline": "ISO_8601_datetime"
}
```

## 🤖 Agent Process Architecture

### Core Agent Components
```python
class Agent:
    def __init__(self, persona_config):
        self.persona = PersonaManager(persona_config)
        self.memory = MemorySystem(sqlite_db)
        self.llm = LLMInterface(provider="ollama")
        self.skills = SkillSystem(self.persona.skills)
        self.communication = MessageHandler(redis_client)
        self.workspace = WorkspaceManager(git_repo)
```

### Agent Types & Specializations

#### Development Agents (9 total)
- **Frontend Specialists**: React, Vue, CSS, UX/UI
- **Backend Engineers**: APIs, databases, microservices
- **DevOps Engineers**: Docker, CI/CD, infrastructure
- **QA Engineers**: Testing, automation, quality assurance
- **Junior Developers**: Learning, pair programming, basic tasks
- **Senior Architects**: System design, code review, mentoring

#### Customer Agent (1)
- **Requirement Analysis**: Convert contracts to user stories
- **Clarification**: Ask questions about ambiguous requirements
- **Acceptance Criteria**: Define success metrics and test cases
- **Feedback**: Provide client perspective on deliverables

#### Manager Agent (1)
- **Project Coordination**: Task assignment and timeline management
- **Conflict Resolution**: Mediate disputes and technical disagreements
- **Resource Allocation**: Balance workload across team members
- **Performance Monitoring**: Track productivity and quality metrics

### Memory & Learning System

#### Short-term Memory (Working Context)
- Current conversation threads
- Active tasks and priorities
- Recent code changes and reviews
- Immediate project context

#### Long-term Memory (SQLite Database)
```sql
-- Agent memory schema
CREATE TABLE memories (
    id INTEGER PRIMARY KEY,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    thread_id TEXT,
    memory_type TEXT, -- experience, skill, relationship, project
    content TEXT,
    importance REAL, -- 0.0 to 1.0
    decay_rate REAL, -- memory fading over time
    tags TEXT -- JSON array of searchable tags
);

CREATE TABLE relationships (
    id INTEGER PRIMARY KEY,
    agent_a TEXT,
    agent_b TEXT,
    relationship_type TEXT, -- mentor, rival, friend, colleague
    strength REAL, -- -1.0 to 1.0
    interactions INTEGER,
    last_interaction DATETIME
);

CREATE TABLE skills (
    id INTEGER PRIMARY KEY,
    agent_name TEXT,
    skill_name TEXT,
    proficiency REAL, -- 0.0 to 1.0
    last_used DATETIME,
    improvement_rate REAL
);
```

#### Learning Mechanisms
- **Documentation Research**: Agents can query external documentation
- **Peer Learning**: Knowledge transfer through code reviews and mentoring
- **Experience-based**: Skills improve through successful project completion
- **Failure Analysis**: Learning from bugs, failed tests, and mistakes

## 🐳 Code Execution & Security

### Docker Runner Architecture
```python
class DockerRunner:
    def __init__(self):
        self.client = docker.from_env()
        self.security_profiles = {
            "python": self.python_security_config(),
            "javascript": self.js_security_config(),
            "general": self.default_security_config()
        }
    
    def execute_code(self, repo_path, command, language="python"):
        return self.client.containers.run(
            image=f"cubiclecoders-{language}:latest",
            command=command,
            volumes={repo_path: {'bind': '/workspace', 'mode': 'rw'}},
            working_dir="/workspace",
            network_disabled=True,  # No internet access
            user="1000:1000",       # Non-root user
            mem_limit="1g",         # Memory limit
            nano_cpus=1_000_000_000, # 1 CPU core
            remove=True,            # Auto-cleanup
            stdout=True,
            stderr=True,
            timeout=300             # 5-minute timeout
        )
```

### Security Measures
- **Network Isolation**: Containers have no internet access
- **Resource Limits**: CPU, memory, and execution time constraints
- **Non-root Execution**: All code runs as unprivileged user
- **Filesystem Isolation**: Only project directory is accessible
- **Security Profiles**: Language-specific security configurations

### Testing & CI Pipeline
```yaml
Pipeline Steps:
  1. Linting: flake8, pylint, black (Python) / eslint (JavaScript)
  2. Unit Tests: pytest, unittest discovery
  3. Integration Tests: API testing, database connectivity
  4. Security Scan: bandit (Python) / npm audit (JavaScript)
  5. Performance Tests: Basic benchmarking
  6. Documentation: Docstring coverage, README validation
```

## 📁 File System Organization

```
CubicleCoders/
├── supervisor/
│   ├── main.py              # Main orchestrator process
│   ├── contract_manager.py  # Contract lifecycle management
│   ├── economy.py          # Financial system
│   └── config/
│       └── supervisor.yaml
├── agents/
│   ├── agent.py            # Base agent implementation
│   ├── persona_manager.py  # Personality and behavior system
│   ├── memory_system.py    # Memory and learning implementation
│   ├── skill_system.py     # Skill progression and specialization
│   └── personas/           # Agent configuration files
│       ├── alice_senior_backend.yaml
│       ├── bob_junior_frontend.yaml
│       └── ...
├── ui/
│   ├── main_window.py      # Main application window
│   ├── office_scene.py     # 2D office graphics
│   ├── agent_sprite.py     # Agent animation and rendering
│   └── assets/
│       ├── sprites/        # Pixel art assets
│       ├── tiles/         # Office floor/wall tiles
│       └── sounds/        # Audio effects
├── runner/
│   ├── docker_runner.py    # Code execution in containers
│   ├── security.py        # Security policies
│   └── images/            # Docker image definitions
│       ├── python.Dockerfile
│       └── javascript.Dockerfile
├── workspace/
│   └── contracts/         # Active and completed projects
│       ├── 0001_calculator/
│       │   ├── repo/      # Git repository
│       │   ├── requirements.md
│       │   ├── design.md
│       │   └── tasks.json
│       └── ...
├── bus/
│   ├── message_router.py   # Redis message handling
│   └── schemas.py         # Message format definitions
└── data/
    ├── agent_memories/    # SQLite databases per agent
    ├── economy.db        # Financial tracking
    └── analytics.db      # Performance metrics
```

## 🔄 Data Flow & Communication Patterns

### Contract Lifecycle
1. **Contract Creation**: User adds new project via UI
2. **Customer Analysis**: Customer agent analyzes requirements
3. **Team Assignment**: Manager agent assigns roles and tasks
4. **Development Phase**: Agents collaborate on implementation
5. **Review Cycles**: Code review, testing, and iteration
6. **Delivery**: Customer agent validates final deliverable
7. **Payment**: Economic system processes payment and bonuses

### Agent Collaboration Patterns
- **Pair Programming**: Two agents work together on complex features
- **Code Reviews**: Senior agents review junior agent submissions
- **Knowledge Sharing**: Agents share solutions and best practices
- **Conflict Resolution**: Manager mediates technical disagreements
- **Mentoring**: Experienced agents teach new skills to juniors

### Git Workflow Integration
```bash
# Each agent works on feature branches
git checkout -b feature/agent-alice/user-authentication

# Agents commit their changes
git add .
git commit -m "Implement JWT authentication middleware"

# Create pull request via message bus
{
  "type": "REVIEW_REQUEST",
  "from": "alice",
  "to": "project.0001.dev",
  "payload": {
    "branch": "feature/agent-alice/user-authentication",
    "diff": "git diff content...",
    "description": "Added JWT auth with proper error handling"
  }
}

# Review process via message exchange
# Approval/rejection via Git merge
```

## 📊 Performance & Monitoring

### Metrics Collection
- **Agent Performance**: Task completion time, code quality scores
- **Team Dynamics**: Collaboration frequency, conflict resolution
- **Economic Indicators**: Revenue, project profitability, agent satisfaction
- **System Health**: Message throughput, response times, error rates

### Logging & Debugging
- **Structured Logging**: JSON-formatted logs with correlation IDs
- **Distributed Tracing**: Track messages across agent processes
- **Performance Profiling**: Monitor CPU, memory, and I/O usage
- **Debug Interface**: Real-time system state inspection

## 🔧 Configuration & Deployment

### Environment Setup
```yaml
# docker-compose.yml
version: '3.8'
services:
  redis:
    image: redis:alpine
    ports: ["6379:6379"]
  
  supervisor:
    build: ./supervisor
    depends_on: [redis]
    volumes:
      - ./workspace:/workspace
      - ./data:/data
  
  # Agent processes spawned dynamically
```

### Configuration Management
- **YAML-based**: Human-readable configuration files
- **Environment Variables**: Runtime configuration overrides
- **Hot Reloading**: Dynamic configuration updates without restart
- **Validation**: Schema validation for configuration files
