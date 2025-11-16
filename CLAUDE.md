# CLAUDE.md - Project Context & Development Guide

## Project Overview

**Project Name:** flows-feedback-loop
**Type:** CrewAI Multi-Agent Feedback Loop System
**Status:** Initial Implementation Complete
**Created:** November 13, 2024
**Last Updated:** November 16, 2024

### Purpose

This project demonstrates CrewAI's advanced feedback loop capabilities through a self-evaluating AI agent system. The primary use case generates and validates Twitter/X posts written in Shakespearean style, implementing an iterative refinement process where posts are automatically reviewed and regenerated until they meet strict quality criteria or max retries are reached.

**Core Objectives:**
- Demonstrate multi-agent orchestration with feedback loops
- Implement automated content validation and iterative refinement
- Showcase CrewAI's Flow system with routing and state management
- Generate creative content that meets specific structural and length constraints

---

## Architecture

### System Design

The project uses **CrewAI's Flow-based architecture** with three specialized crews working in coordination:

```
┌─────────────────────────────────────────────────────────────┐
│                   ShakespeareXPostFlow                      │
│                                                             │
│  ┌──────────────────┐      ┌──────────────────┐           │
│  │ ShakespeareCrew  │─────▶│ XPostReviewCrew  │           │
│  └──────────────────┘      └──────────────────┘           │
│          │                          │                      │
│          │                          ▼                      │
│          │                    ┌──────────┐                │
│          │                    │  Router  │                │
│          │                    └──────────┘                │
│          │                          │                      │
│          │         ┌────────────────┼────────────┐        │
│          │         ▼                ▼            ▼        │
│          │    [completed]      [retry]    [max_retry]    │
│          │         │                │            │        │
│          │         ▼                │            ▼        │
│          │    Save Result  ◀────────┘       Log Failure  │
│          │         │                                      │
│          │         ▼                                      │
│          │    x_post.txt                                  │
└─────────────────────────────────────────────────────────────┘
```

### Components

#### 1. **ShakespeareCrew** (`shakespeare_crew/`)
- **Agent:** Shakespearean Bard
- **Role:** Generate sarcastic, playful "hot takes" in Shakespearean style
- **Tools:** CharacterCounterTool
- **Input:** Topic + optional feedback from previous iteration
- **Output:** X post (raw text)

**Configuration:**
```yaml
Goal: Create engaging, witty content that sounds authentically Shakespearean
Constraints:
  - Max 280 characters
  - No emojis
  - Sarcastic/playful tone
```

#### 2. **XPostReviewCrew** (`x_post_review_crew/`)
- **Agent:** X Post Verifier
- **Role:** Validate posts against strict criteria and provide actionable feedback
- **Tools:** CharacterCounterTool
- **Input:** X post text
- **Output:** Structured validation result (Pydantic model)

**Validation Criteria:**
1. Character count: 200-280 inclusive
2. No emojis present
3. No additional commentary (just the post)
4. Follows 1-3-1 structure:
   - 1 bold statement (hook)
   - 3 lines of supporting information
   - 1 summary sentence
5. Quality checks: rhythm, word choice, structure

**Output Schema:**
```python
{
    "valid": bool,
    "feedback": str  # Actionable improvement suggestions
}
```

#### 3. **PoemCrew** (`poem_crew/`)
- **Agent:** CrewAI Poem Writer
- **Role:** Generate poems about CrewAI
- **Status:** ⚠️ **Not integrated in main flow** - Implemented but unused
- **Purpose:** Demonstrates multi-crew flexibility

#### 4. **ShakespeareXPostFlow** (`main.py`)
The main orchestration layer that coordinates the feedback loop.

**State Management:**
```python
class ShakespeareXPostFlowState:
    x_post: str = ""          # Current post content
    feedback: str = None      # Reviewer feedback
    valid: bool = False       # Validation status
    retry_count: int = 0      # Current retry attempt (max 3)
```

**Flow Methods:**

- `@start("retry")` **generate_shakespeare_x_post()**
  - Triggers on flow start and "retry" route
  - Calls ShakespeareCrew with topic and feedback
  - Updates state.x_post with result

- `@router()` **evaluate_x_post()**
  - Checks retry_count (max 3)
  - Calls XPostReviewCrew for validation
  - Updates state (valid, feedback, retry_count)
  - Routes to: "completed", "retry", or "max_retry_exceeded"

- `@listen("completed")` **save_result()**
  - Saves valid post to `x_post.txt`
  - Terminal success state

- `@listen("max_retry_exceeded")` **max_retry_exceeded_exit()**
  - Logs failure details
  - Terminal failure state

### Custom Tools

**CharacterCounterTool** (`tools/CharacterCounterTool.py`)
- Simple utility for accurate character counting
- Used by both Shakespeare and Review crews
- Helps agents stay within Twitter's 280-character limit

---

## Technology Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| **AI Framework** | CrewAI | 0.79.4 |
| **Language** | Python | 3.10-3.13 |
| **Validation** | Pydantic | (via CrewAI) |
| **Environment** | python-dotenv | ≥1.0.1 |
| **Build System** | pyproject.toml | Modern Python |
| **Package Manager** | pip / UV | Optional UV |

**Key Dependencies:**
```
crewai[tools]==0.79.4,<1.0.0
python-dotenv>=1.0.1
```

---

## Current State

### ✅ What's Been Implemented

**Complete Features:**
- ✅ Full flow orchestration with routing logic
- ✅ State management with Pydantic models
- ✅ Three specialized AI crews (Shakespeare, Review, Poem)
- ✅ Custom character counting tool
- ✅ YAML-based agent and task configuration
- ✅ Retry mechanism (max 3 attempts)
- ✅ File-based output persistence
- ✅ Flow visualization support (`crewai run plot`)
- ✅ Structured validation with actionable feedback
- ✅ Entry points for kickoff and plot commands

**Project Structure:**
```
flows-feedback-loop/
├── README.MD                          # Setup guide
├── requirements.txt                   # Root dependencies
├── CLAUDE.md                          # This file
├── self_evaluation_loop_flow.png      # Flow diagram (163 KB)
└── self_evaluation_loop_flow/
    ├── pyproject.toml                 # Project config
    ├── src/self_evaluation_loop_flow/
    │   ├── main.py                    # Flow orchestration (76 lines)
    │   ├── crews/
    │   │   ├── shakespeare_crew/       # X post generation
    │   │   ├── x_post_review_crew/     # Validation & feedback
    │   │   └── poem_crew/              # Poem generation (unused)
    │   └── tools/
    │       ├── CharacterCounterTool.py # Character counting
    │       └── custom_tool.py          # Template for new tools
```

**Total Code:** 375 lines across 18 files

### ✅ What Works Well

**Strengths:**
1. **Feedback Loop Mechanism** - Successfully iterates on content until validation passes
2. **State Management** - Clean Pydantic-based state tracking across flow steps
3. **Router Logic** - Correctly routes based on validation results and retry count
4. **Agent Coordination** - Shakespeare and Review crews work together seamlessly
5. **Character Counting** - Custom tool provides accurate counts for both crews
6. **File Persistence** - Valid posts are saved to `x_post.txt`
7. **Configuration** - YAML files make agents/tasks easy to modify
8. **Code Quality** - Clean, organized, follows CrewAI conventions

**Example Output:**
The system has successfully generated posts like:
```
Behold the great folly of flying cars!
The skies become a new battleground for road ragers,
whilst we mortals fear the falling debris of our former chariots.
A bold leap into chaos, or a flight of fancy?
Pray, let us keep our feet on the ground, dear friends!
```

### ⚠️ Known Issues & Limitations

**Current Gaps:**

1. **No Test Coverage**
   - Zero unit tests or integration tests
   - No validation of edge cases
   - Untested error conditions

2. **Limited Error Handling**
   - No try/catch blocks for API failures
   - No handling for network issues
   - No graceful degradation

3. **Basic Logging**
   - Only `print()` statements
   - No log levels or structured logging
   - Difficult to debug production issues

4. **PoemCrew Not Integrated**
   - Fully implemented but unused in main flow
   - Unclear if it's planned or abandoned
   - Creates confusion about project scope

5. **Hardcoded Topic**
   - Topic "Flying cars" is hardcoded in main.py:25
   - No CLI or config-based topic input
   - Limits reusability

6. **No Metrics/Analytics**
   - No tracking of success rates
   - No performance metrics
   - No insights into retry patterns

7. **Single Use Case**
   - Only supports X/Twitter posts
   - Locked to Shakespearean style
   - No extensibility for other platforms

8. **Environment Setup**
   - Requires manual `.env` configuration
   - No `.env.example` template provided
   - Missing OPENAI_API_KEY setup docs

### 🔄 What Hasn't Worked

**Areas of Concern:**

- **No evidence of failures** in git history (single commit)
- **Testing gap** means edge cases may be broken
- **Manual verification required** - no automated quality assurance
- **Production readiness** - lacks monitoring, logging, error recovery

---

## What's Next to Do

### 🎯 High Priority

**1. Add Comprehensive Test Suite**
```python
# Recommended tests:
tests/
├── test_character_counter.py      # Tool accuracy
├── test_shakespeare_crew.py       # Post generation
├── test_review_crew.py            # Validation logic
├── test_flow_orchestration.py     # Flow routing
├── test_retry_logic.py            # Max retry behavior
└── test_validation_criteria.py    # 1-3-1 structure, emojis
```

**Priority:** 🔴 Critical
**Effort:** Medium (2-3 days)
**Impact:** Enables confident iteration and prevents regressions

**2. Implement Proper Logging**
```python
# Replace print() with structured logging
import logging

logger = logging.getLogger(__name__)
logger.info("Generated post", extra={"post": x_post, "attempt": retry_count})
```

**Priority:** 🔴 High
**Effort:** Low (4-6 hours)
**Impact:** Better debugging and production monitoring

**3. Add Error Handling**
```python
# Wrap API calls with error handling
try:
    result = ShakespeareCrew().crew().kickoff(inputs={...})
except CrewAIException as e:
    logger.error(f"Crew failed: {e}")
    # Implement fallback or retry logic
```

**Priority:** 🔴 High
**Effort:** Medium (1-2 days)
**Impact:** Production stability and resilience

### 🚀 Medium Priority

**4. Make Topic Configurable**
- Add CLI argument for topic input
- Support config file for default topics
- Enable batch processing of multiple topics

**Priority:** 🟡 Medium
**Effort:** Low (2-3 hours)
**Impact:** Increased reusability

**5. Decide on PoemCrew**
- Either integrate into flow OR remove entirely
- If keeping: create separate flow or multi-output flow
- If removing: clean up codebase

**Priority:** 🟡 Medium
**Effort:** Low (1-2 hours)
**Impact:** Codebase clarity

**6. Add Metrics & Analytics**
- Track success rate by topic
- Monitor retry patterns
- Measure time per generation
- Log character count distributions

**Priority:** 🟡 Medium
**Effort:** Medium (1-2 days)
**Impact:** Insights for optimization

**7. Create .env.example**
```bash
# .env.example
OPENAI_API_KEY=your_api_key_here
MODEL_NAME=gpt-4  # or gpt-3.5-turbo
MAX_RETRIES=3
OUTPUT_FILE=x_post.txt
```

**Priority:** 🟡 Medium
**Effort:** Low (30 minutes)
**Impact:** Better developer experience

### 🔮 Future Enhancements

**8. Multi-Platform Support**
- LinkedIn posts (3000 char limit, professional tone)
- Instagram captions (2200 chars, visual-focused)
- Blog intros (no limit, long-form)

**9. Multiple Writing Styles**
- Modern/casual
- Professional/corporate
- Humorous/satirical
- Technical/educational

**10. Advanced Features**
- A/B testing different writing styles
- Sentiment analysis of generated posts
- Audience targeting parameters
- Hashtag generation and validation
- Thread generation (multi-post sequences)

**11. Web Interface**
- Streamlit/Gradana dashboard
- Real-time flow visualization
- Manual feedback override
- Post history viewer

**12. Production Deployment**
- Docker containerization
- API endpoint (FastAPI)
- Queue-based processing
- Horizontal scaling support

---

## Development Guidelines

### Running the Project

**1. Initial Setup:**
```bash
# Clone and navigate
cd flows-feedback-loop/self_evaluation_loop_flow

# Create virtual environment
python3.12 -m venv .venv
source .venv/bin/activate  # Mac/Linux
# .venv\Scripts\activate   # Windows

# Install dependencies
crewai install
# or: pip install -e .
```

**2. Configure Environment:**
```bash
# Create .env file
echo "OPENAI_API_KEY=your_key_here" > .env
```

**3. Run the Flow:**
```bash
# Using entry point
crewai run

# Or using Python directly
python src/self_evaluation_loop_flow/main.py

# Or using installed command
kickoff
```

**4. Visualize Flow:**
```bash
# Generate flow diagram
crewai run plot
# or: plot

# Output: self_evaluation_loop_flow.png
```

### Adding New Crews

```bash
# From project root
crewai flow add-crew <crew_name>

# This creates:
# - crews/<crew_name>/<crew_name>.py
# - crews/<crew_name>/config/agents.yaml
# - crews/<crew_name>/config/tasks.yaml
```

### Creating Custom Tools

```python
# tools/my_custom_tool.py
from crewai.tools import BaseTool
from typing import Type
from pydantic import BaseModel, Field

class MyToolInput(BaseModel):
    argument: str = Field(..., description="Description")

class MyCustomTool(BaseTool):
    name: str = "My Tool Name"
    description: str = "What the tool does"
    args_schema: Type[BaseModel] = MyToolInput

    def _run(self, argument: str) -> str:
        # Implementation
        return result
```

### Code Style

- **Python Version:** 3.10-3.13
- **Formatting:** Follow PEP 8
- **Type Hints:** Use for all function signatures
- **Docstrings:** Add for all public methods
- **YAML:** 2-space indentation for configs

### Git Workflow

**Current Branch:** `claude/add-project-documentation-014LzC5KdVszu9JbXWysohBv`

**Commit Guidelines:**
```bash
# Good commit messages:
git commit -m "Add comprehensive test suite for flow orchestration"
git commit -m "Fix character counter edge case for Unicode"
git commit -m "Refactor: Extract validation logic to separate module"

# Bad commit messages:
git commit -m "fixes"
git commit -m "wip"
git commit -m "update"
```

**Branching:**
- Development branches: `claude/*`
- Always push to designated branch (see Git Development Branch Requirements)
- Use `git push -u origin <branch-name>` for first push

---

## Key Files Reference

| File | Purpose | Lines | Status |
|------|---------|-------|--------|
| `main.py` | Flow orchestration | 76 | ✅ Complete |
| `shakespeare_crew.py` | X post generation | 35 | ✅ Complete |
| `x_post_review_crew.py` | Validation | 50 | ✅ Complete |
| `poem_crew.py` | Poem generation | 31 | ⚠️ Unused |
| `CharacterCounterTool.py` | Char counting | 20 | ✅ Complete |
| `pyproject.toml` | Project config | 17 | ✅ Complete |
| `shakespeare_crew/config/agents.yaml` | Bard agent config | - | ✅ Complete |
| `x_post_review_crew/config/tasks.yaml` | Validation criteria | - | ✅ Complete |

---

## Troubleshooting

### Common Issues

**1. "Module not found" errors**
```bash
# Ensure you're in the project directory and venv is activated
cd self_evaluation_loop_flow
source .venv/bin/activate
pip install -e .
```

**2. "OPENAI_API_KEY not set"**
```bash
# Create .env file with your API key
echo "OPENAI_API_KEY=sk-..." > .env
```

**3. Flow doesn't retry**
```bash
# Check retry_count logic in main.py:32
# Max is 3, verify it's not being reset
```

**4. Character count validation fails**
```bash
# Verify CharacterCounterTool is imported in crew config
# Check that tool is added to agent's tools list
```

### Debug Mode

```python
# Add to main.py for verbose logging
import os
os.environ["CREWAI_VERBOSE"] = "true"
```

---

## Resources

**CrewAI Documentation:**
- [CrewAI Docs](https://docs.crewai.com)
- [Flows Guide](https://docs.crewai.com/concepts/flows)
- [Custom Tools](https://docs.crewai.com/concepts/tools)

**Project Repository:**
- **Location:** `/home/user/flows-feedback-loop`
- **Branch:** `claude/add-project-documentation-014LzC5KdVszu9JbXWysohBv`
- **Created:** 2024-11-13
- **Commits:** 1 (initial commit c152d82)

**Support:**
- CrewAI Community: [Discord](https://discord.gg/crewai)
- Issues: Create in project repository
- Documentation: See README.MD files

---

## Summary

This project successfully demonstrates CrewAI's feedback loop capabilities through a well-architected multi-agent system. The implementation is clean and functional, with strong foundations in flow orchestration, state management, and agent coordination.

**Current Status:** ✅ **Functional MVP** - Core features work well
**Production Readiness:** ⚠️ **Needs Work** - Lacks testing, logging, error handling
**Next Steps:** Focus on test coverage, proper logging, and error resilience

**Key Strengths:**
- Clean architecture with clear separation of concerns
- Effective feedback loop implementation
- Well-structured YAML configurations
- Good code organization

**Key Weaknesses:**
- No automated testing
- Limited error handling
- Basic logging (print statements)
- Hardcoded configuration values

**Recommended Path Forward:**
1. Add test suite (high priority)
2. Implement proper logging (high priority)
3. Add error handling (high priority)
4. Make topic configurable (medium priority)
5. Decide on PoemCrew fate (medium priority)
6. Add metrics and analytics (medium priority)
7. Consider multi-platform expansion (future)

---

**Last Updated:** November 16, 2024
**Document Version:** 1.0
**Maintained By:** Claude AI Assistant
