---
theme: neversink
---
# Agentic Development Alignment
## Kickoff

---

## Learning Objectives

What you will learn and build together:

* Understanding agentic development workflows through hands-on practice
* Establishing effective human-AI collaboration patterns
* Mastering the art of guiding AI through context engineering
* Developing documentation as a teaching tool for AI agents
* Applying knowledge in real-world scenarios (Phase 1: you-know-that; Phase 2: TBD)

---

## Learning Environment

How we'll work together:

* Open virtual study room for continuous discussion and collaboration
  - **All sessions will be recorded for review and reflection**
* Daily check-ins to share progress and insights
* Individual mentoring sessions as needed
* Self-paced learning structure (no formal sprints yet)
* Note: Claude Code accounts pending - we'll start with fundamentals first
* Hands-on application begins: 10/21 (with QA team involvement)

---

## Three Core Domains

Our curriculum covers three interconnected areas:

1. **Agent Fundamentals** - Understanding AI agent principles and capabilities
2. **Claude Code Practical** - Hands-on experience with Claude Code tools and workflows
3. **Workflow Design** - Architecting effective human-AI collaboration patterns

---

## Development Artifacts Relationship (WIP)

<div class="mermaid-container">

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'18px'}}}%%
graph LR
    subgraph Requirements
        PRD[PRD]
        WF[Wireframe]
    end

    subgraph Contracts
        API[API Spec]
    end

    subgraph Specifications
        FE_SPEC[FE Tech Spec]
        BE_SPEC[BE Tech Spec]
    end

    subgraph Implementation
        AGENT(Agent)
        SUB_AGENT1(Sub Agent1)
        SUB_AGENT2(Sub Agent2)
        FE_IMPL[FE Implementation]
        BE_IMPL[BE Implementation]
    end

    subgraph Context
        subgraph Support
            DS[Design System]
            GUIDE[Guidance Docs]
        end

        subgraph CBK[Current Base Knowledge]
            FE_CODE[FE Codebase]
            BE_CODE[BE Codebase]
        end
    end

    FE_CODE --> FE_SPEC
    BE_CODE --> BE_SPEC

    Implementation --feedback--> PRD

    AGENT --create PRP--> SUB_AGENT1
    AGENT --create PRP--> SUB_AGENT2


    PRD --> WF
    PRD --> API
    WF --> FE_SPEC

    API --> FE_SPEC
    API --> BE_SPEC

    DS --> FE_SPEC

    GUIDE --> FE_SPEC
    GUIDE --> BE_SPEC

    FE_SPEC --> AGENT
    BE_SPEC --> AGENT

    SUB_AGENT1 --> FE_IMPL
    SUB_AGENT2 --> BE_IMPL

    style PRD fill:#e1f5ff
    style WF fill:#fff4e1
    style API fill:#ffe1f5
    style FE_SPEC fill:#e1ffe1
    style BE_SPEC fill:#e1ffe1
    style FE_CODE fill:#f0e1ff
    style BE_CODE fill:#f0e1ff
    style GUIDE fill:#ffffcc
    style DS fill:#fff4e1
    style AGENT fill:#ffd700
    style FE_IMPL fill:#d4edda
    style BE_IMPL fill:#d4edda
    style Context fill:#f5f5f5,stroke:#999,stroke-width:2px
```

</div>

<style>
.mermaid-container {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  height: 100%;
}

.mermaid-container .mermaid {
  width: 60%;
  height: 60%;
}

</style>

---

## Setting Expectations

**This is a rigorous research and learning program.**

Think of this as graduate-level coursework:
* Not about quick AI prompts and shortcuts
* Requires deep engagement with fundamental concepts
* Demands critical thinking and systematic exploration

---

## Learning Activities

Your curriculum includes:

* **Curated readings** - Study assigned materials and discover complementary resources
* **Guided discussions** - Engage with technical concepts and share insights
  * Contribute your domain expertise to shape our collective understanding
* **Deep technical reading** - AI documentation and domain-specific materials
  * You'll learn to view your expertise through a new lens: teaching AI
  > 自己能寫出程式碼跟能指導 AI 寫出程式碼是不同事
* **Documentation practice** - Extensive writing to develop specification skills
  * Baseline: [API Design Principle](https://vivotek-it.github.io/api-design-principle-beta/list)
  * Advanced: Explore new documentation paradigms (no upper limit!)
---

## Learning Activities (Continued)

* **Experimental methodology** - Design and conduct controlled experiments
* **Iterative refinement** - The scientific method applied to AI collaboration
  * Document → Direct AI → Validate → Reflect → Improve
  > Example: To improve command output quality, propose hypotheses, design experiments with controlled variables, analyze results
* **Tool development** - Build instruments to support your research
  * Expect significant hands-on tool creation
* **Collaborative research** - Work across disciplines
  > You may need to support or learn from other domains

---

## Prerequisites for This Course

To succeed in this program, you:

* <span class="rfc-must">MUST</span> have technical proficiency in your domain (frontend/backend/design)
* <span class="rfc-must">MUST</span> be able to articulate technical concepts clearly in written documentation
* <span class="rfc-must">MUST</span> accept technical guidance and follow assigned research directions

<style>
.rfc-must {
  color: #dc3545;
  font-weight: bold;
}

.rfc-should {
  color: #ffc107;
  font-weight: bold;
}
</style>

---

## What I Hope to See From You

Beyond the basics, strong students:

* <span class="rfc-should">SHOULD</span> demonstrate self-directed learning and proactive research habits
* <span class="rfc-should">SHOULD</span> be able to design and conduct systematic experiments
* <span class="rfc-should">SHOULD</span> communicate ideas, feedback, and proposals effectively
* <span class="rfc-should">SHOULD</span> demonstrate attention to detail and commitment to quality standards
* <span class="rfc-should">SHOULD</span> be prepared to read unspecified documents and share insights
  * Including but not limited to: AI-related Reddit discussions, Hacker News, YouTube videos
  > *I hope you'll actively explore and share any materials that could benefit our research*
  * Academic papers are **out of scope** - focus on practical industry discussions
  > 不過我們不用去讀論文


<style>
.rfc-must {
  color: #dc3545;
  font-weight: bold;
}

.rfc-should {
  color: #ffc107;
  font-weight: bold;
}
</style>

---

## For example

* If you happened to read a new material about Agent Workflow, you MAY need to think what it could benefit our research

1. Seeing `KV Cache` in this: [Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/zh-tw/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)

2. Can we apply it to our design?

3. Propose, experiment, validate, reflect, improve.

---

## Learning Outcomes

By the end of this program, you'll master:

* [Agentic Coding Principles](https://vivotek-it.github.io/web-coding-style-beta/ai-agent-coding) - our north star
* Achieving 50%-70% AI-generated code/docs in this initial phase
  * When AI output doesn't meet standards, you <span class="rfc-may">MAY</span> complete it manually
  * However, we <span class="rfc-should">SHOULD</span> treat this as a learning opportunity - improve AI results through better context engineering

<style>
.rfc-must {
  color: #dc3545;
  font-weight: bold;
}

.rfc-should {
  color: #ffc107;
  font-weight: bold;
}

.rfc-may {
  color: #17a2b8;
  font-weight: bold;
}
</style>

---

## Advanced Topics: Agentic Frameworks

As you progress, you'll explore:

* Evaluation of existing frameworks - you <span class="rfc-may">MAY</span> need to assess different approaches
  - You <span class="rfc-may">MAY</span> even develop your own framework as part of your research

* Recommended starting points for exploration:
  - [Context Engineering Intro](https://github.com/coleam00/context-engineering-intro/tree/main)
  - [Superclaude](https://github.com/SuperClaude-Org/SuperClaude_Framework)
  - [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD)
  - [Awesome Claudecode](https://github.com/hesreallyhim/awesome-claude-code)
  - [Claudelog](https://claudelog.com/)

<style>
  .rfc-may {
    color: #17a2b8;
    font-weight: bold;
  }
</style>
---

## Required Reading & Viewing
### Domain 1: Agent Fundamentals

**Lecture Videos:**
* 台大電機李宏毅教授，生成式人工智慧與機器學習導論
  * [Lecture 1: 原理](https://www.youtube.com/watch?v=TigfpYPJk1s) - Foundational principles
  * [Lecture 2: 上下文工程](https://www.youtube.com/watch?v=lVdajtNpaGI) - Context engineering
  * [Lecture 3: 內部運作](https://www.youtube.com/watch?v=8iFvM7WUUs8) - Inner workings
* [Advanced Context Engineering](https://www.youtube.com/watch?v=IS_y40zY-hc) - Advanced concepts
* [Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
* [Manus AI Agent Context Engineering](https://manus.im/zh-tw/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
---

## Required Reading & Viewing
### Domain 2: Claude Code Practical

**Applied Techniques:**
* [Video: Claude Code Best Practices](https://www.youtube.com/watch?v=gv0WHhKelSE)
  - [Article: Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)
* [Mastering Claude Code](https://www.youtube.com/watch?v=hOqgFNlbrYE)
* [Write Tools for Agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
* [Claudelog](https://claudelog.com/)
---

## Required Reading & Viewing
### Domain 3: Workflow Design

**Industry Case Studies:**
* [C.Lab Reshape development flow](https://medium.com/%E6%BC%B8%E5%BC%B7%E5%AF%A6%E9%A9%97%E5%AE%A4-crescendo-lab-engineering-blog/making-an-impact-beyond-delivery-how-engineers-reshape-product-development-with-ai-f46560449d2f)
* [AI DLC](https://ithelp.ithome.com.tw/users/20149301/ironman/8437)

---
layout: cover
---

# Laboratory Work

---

## Lab 1: [Foundational Knowledge] Synthesis & Discovery

* Submit notes/report synthesizing required materials
* **<span class="rfc-must">MUST</span> include** one resource you discovered independently (article or video)
* **<span class="rfc-must">MUST</span> commit a markdown format document to the repository**

<style>
.rfc-must {
  color: #dc3545;
  font-weight: bold;
}
</style>

---

## Lab 1x: Design Context Engineering Lectures for others

---

## Lab 2: [Practical Knowledge] Claude Code Best Practices Documentation

Claude Code is evolving fast, so the best practices are also changing.

Try to research and document the latest best practices.

* Document latest Claude Code best practices based on official resources
* **<span class="rfc-must">MUST</span> commit a markdown format document to the repository**

<style>
.rfc-must {
  color: #dc3545;
  font-weight: bold;
}
</style>
---

## Lab 3: [Workflow Design] Proposal to change

* Topic: "Guiding AI Agents in [Your Domain]"
* Propose a systematic approach based on your expertise
* **<span class="rfc-must">MUST</span> commit a markdown format document to the repository**

<style>
.rfc-must {
  color: #dc3545;
  font-weight: bold;
}
</style>

---

## Lab N+1: Agentic Framework Evaluation (w/ Claude Code)

* Comparative analysis of Agentic Frameworks(BMAD, SuperClaude, etc.)
* Evidence-based assessment and recommendations
* **<span class="rfc-must">MUST</span> commit a markdown format document to the repository**

<style>
.rfc-must {
  color: #dc3545;
  font-weight: bold;
}
</style>

---

## Lab N+2: Tool Development (Claude Code)

* Build development tools using Claude Code
* Create custom slash commands for Claude Code

---

## Q&A

Any questions?

---

# Week 1 Schedule

Your first week's focus:

* Study assigned materials (readings & videos)
* Take comprehensive notes
* Prepare your synthesis report
* Engage in group discussions

