# 🦾 CreatorDotAi: Multi-Agent Autonomous Software Factory

An enterprise-grade, serverless multi-agent autonomous software development factory deployed on Google Cloud Platform (GCP). The system securely translates natural language software development and operational instructions into validated, tested, and peer-reviewed code patches.

To keep this complex architecture organized and intuitive, the specialized services are named after characters from the **Teenage Mutant Ninja Turtles**—mapping each agent’s operational role directly to their canonical skills.

---

## 🗺️ System Architecture

This sequence diagram illustrates the complete asynchronous flow of data, from user instruction submission to TDD compilation, automated SRE error interception, and FinOps budget safeguarding.

```mermaid
sequenceDiagram
    actor User as User / DevOps Engineer
    participant Portal as Corporate Portal (IAP SSO)
    participant Splinter as Master Splinter (Orchestrator)
    participant Tasks as GCP Cloud Tasks Queue
    participant Leonardo as Leonardo (Architect)
    participant Donatello as Donatello (Coder)
    participant Casey as Casey Jones (SRE Canary)
    participant Fugitoid as Fugitoid (FinOps)

    User->>Portal: Enqueue natural language instruction
    Portal->>Splinter: Asynchronous POST /task
    Splinter->>Tasks: REST Enqueue background job (Concurrency=1)
    Tasks->>Splinter: Dispatch task execution
    Splinter->>Leonardo: Request Architecture Blueprint
    Leonardo-->>Splinter: Return structured JSON spec & design
    Splinter->>Donatello: Dispatch code-writing loop
    Note over Donatello: Clone target repo, run TDD pytest compile loops
    
    alt Successful compilation & test pass
        Donatello->>GitHub: Open Pull Request
        Donatello-->>Splinter: Callback with Pull Request URL
        Splinter-->>User: Mark COMPLETED (Task Monitor Tab)
    else Compilation or pytest failure
        Donatello-->>Splinter: Callback with failure stack-trace
        Splinter->>Casey: Activate SRE Gateway (resolve-error)
        Note over Casey: Query Search Grounding, diagnose exception
        Casey->>Donatello: Dispatch autonomous self-heal loop
        Note over Donatello: Apply patch, run tests, and open Pull Request
    end
    
    opt Budget Breach Event (FinOps)
        Fugitoid->>Portal: Update Ingress to 'internal' (locks down traffic)
        Note over Portal: Browser receives HTTP 404 (Budget Lockdown)
        User->>Fugitoid: Run budget recovery (simulated_cost <= budget_limit)
        Fugitoid->>Portal: Restore Ingress to 'internal-and-cloud-load-balancing'
        Note over Portal: Service successfully unpaused and online
    end