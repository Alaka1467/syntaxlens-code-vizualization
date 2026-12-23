# 🔍 SyntaxLens – Interactive Code Execution & Memory Visualizer

**Understand how code executes, not just what it outputs.**

SyntaxLens is an interactive web-based code visualization and learning platform designed to help students understand program execution through step-by-step tracing, variable-state inspection, memory visualization, and AI-assisted explanations.

Initially focused on **C and Python**, the platform aims to bridge the gap between writing code and understanding what happens internally during execution.

## 📌 Project Overview

Understanding program output is only one part of learning programming. Understanding how variables change, how functions execute, how memory is organized, and why errors occur is equally important.

SyntaxLens aims to make these concepts easier to understand through an interactive workspace where users can explore program execution step by step.

The project brings together three key areas:

- **Computer Science Fundamentals:** Execution tracing, variable tracking, memory visualization, and data structure behaviour.
- **Cybersecurity & Secure Coding:** Identification of selected unsafe coding patterns and explanations of potential security risks.
- **Applied AI:** Context-aware explanations of execution traces, programming errors, and code behaviour.

## ✨ Planned Features

### 1. Interactive Execution & Memory Visualizer

- Step-by-step execution tracing for C and Python.
- Forward, backward, and jump navigation.
- Variable values and scope inspection.
- Function call-stack visualization.
- Visualization of arrays, pointers, linked lists, stacks, queues, and trees.
- Memory-state inspection at selected execution steps.

### 2. Security & Bug Diagnostics

- Identification of selected unsafe coding patterns.
- Detection of common programming mistakes.
- Analysis of selected runtime errors and execution issues.
- Explanations of potential security implications.
- Suggestions for safer coding practices.

### 3. AI-Powered Explanations

- Beginner-friendly explanations based on execution traces.
- Contextual explanations of variable changes and function calls.
- Simplified compiler and runtime error explanations.
- Small examples to demonstrate programming concepts.

### 4. Educational Resource Library

- C and Python syntax references.
- Programming examples and starter templates.
- Data structure and algorithm demonstrations.
- Concept-based learning resources.

## 🏗️ System Architecture

SyntaxLens is designed around a modular architecture consisting of a web client, backend services, execution-tracing engine, analysis components, and database layer.

```text
                  ┌─────────────────────────┐
                  │       Web Client        │
                  │ Editor + Trace Player   │
                  └────────────┬────────────┘
                               │
                           REST API
                               │
                  ┌────────────▼────────────┐
                  │     FastAPI Backend     │
                  └────────────┬────────────┘
                               │
             ┌─────────────────┼─────────────────┐
             │                 │                 │
             ▼                 ▼                 ▼
      ┌────────────┐    ┌────────────┐    ┌────────────┐
      │ Execution  │    │ Analysis   │    │ Database   │
      │ Tracer     │    │ & AI Engine│    │ Layer      │
      └─────┬──────┘    └────────────┘    └────────────┘
            │
            ▼
      ┌────────────┐
      │ Isolated   │
      │ Execution  │
      │ Environment│
      └────────────┘
```

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| Frontend | HTML5, CSS3, JavaScript |
| Python Tracing | Python `sys.settrace` |
| C Tracing | GDB and trace processing |
| Code Execution | Isolated execution environment |
| AI Integration | Google Gemini API |
| Database | SQLite / PostgreSQL |
| Version Control | Git and GitHub |

*The technology stack may evolve during development.*

## 🚀 Development Roadmap

Development is organized into phases, with each phase building on the previous one.

### Phase 1 – Project Foundation

- [ ] Define system architecture.
- [ ] Set up the project structure.
- [ ] Configure the Python development environment.
- [ ] Initialize the FastAPI backend.
- [ ] Design the initial frontend interface.

### Phase 2 – Python Execution Tracing

- [ ] Implement Python code input.
- [ ] Capture line-by-line execution events.
- [ ] Track variable values and scope changes.
- [ ] Implement execution-step navigation.
- [ ] Display execution history.

### Phase 3 – Interactive Visualization

- [ ] Build the execution timeline.
- [ ] Create variable-state visualization.
- [ ] Visualize function calls and stack frames.
- [ ] Add selected data structure visualizations.
- [ ] Support forward and backward navigation.

### Phase 4 – C Execution Tracing

- [ ] Implement C compilation and execution.
- [ ] Integrate GDB-based tracing.
- [ ] Capture variable and pointer information.
- [ ] Visualize stack and memory relationships.
- [ ] Integrate C traces into the visualization interface.

### Phase 5 – Security & Bug Diagnostics

- [ ] Implement basic static code checks.
- [ ] Identify selected unsafe coding patterns.
- [ ] Display diagnostic messages.
- [ ] Explain common programming errors.
- [ ] Suggest safer coding alternatives.

### Phase 6 – AI-Powered Explanations

- [ ] Integrate the Gemini API.
- [ ] Design structured trace-based prompts.
- [ ] Generate contextual code explanations.
- [ ] Explain selected compiler and runtime errors.
- [ ] Add beginner-friendly examples.

### Phase 7 – Learning Resources & Refinement

- [ ] Create a C and Python learning library.
- [ ] Add programming templates and examples.
- [ ] Improve interface usability.
- [ ] Perform functional and security testing.
- [ ] Complete project documentation.

## 🔐 Security Considerations

Executing user-submitted source code introduces security risks. SyntaxLens is designed with the following considerations:

- **Execution Isolation:** Submitted programs should execute in isolated environments rather than directly on the application server.
- **Resource Restrictions:** Apply execution time, CPU, memory, and trace-step limits.
- **Network Restrictions:** Disable unnecessary network access within execution environments.
- **Credential Protection:** Store API keys and sensitive configuration outside source control.
- **Input Validation:** Validate submitted code and API requests.
- **Defensive Analysis:** Treat static diagnostics as indicators of potential issues, not guarantees of vulnerability detection.

## 📂 Project Structure

The intended project structure is:

```text
SyntaxLens/
│
├── frontend/
│   ├── index.html
│   ├── css/
│   └── js/
│
├── backend/
│   ├── main.py
│   ├── routes/
│   ├── services/
│   └── tracing/
│
├── execution/
│   ├── python/
│   └── c/
│
├── analysis/
│
├── database/
│
├── tests/
├── docs/
│
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## 🎯 Project Goals

SyntaxLens aims to make programming concepts more understandable by connecting source code with its actual execution behaviour.

Through the combination of software engineering, execution tracing, visualization, AI-assisted learning, and secure coding awareness, the project explores how complex programming concepts can be presented in a more intuitive way.

## 📜 License

To be determined.

---

**SyntaxLens — See the execution. Understand the logic.**
