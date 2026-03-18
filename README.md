# Grafos AI: The AI Agent for Terraform Infrastructure

[Grafos AI](https://grafos.ai) is an intelligent layer for Infrastructure as Code (IaC) that helps teams understand, manage, and secure Terraform at scale. It combines live infrastructure visualization, a context-aware AI assistant, and natural language policy enforcement.

## Core Capabilities

### 🤖 Infrastructure Assistant (LLM Interface)
Stop reverse-engineering undocumented modules. Grafos provides an embedded AI assistant that understands your specific Terraform context.
* **Context-Aware Debugging:** Get actionable fixes for misconfigurations within your codebase.
* **Module Decoding:** View plain-English explanations of complex resource relationships.
* **Investigation Persistence:** Pick up complex infrastructure investigations exactly where you left off.

### 🛡️ Plain-English Compliance
Enforce security and cost guardrails without the steep learning curve of Rego or Sentinel. 
* **Natural Language Policies:** Define infrastructure guardrails in simple English.
* **Proactive Enforcement:** Catch risky misconfigurations directly in the Pull Request (PR) process.
* **Remediation Steps:** Every policy violation includes an explanation and suggested fixes.

### 🗺️ Live Infrastructure Mapping
Eliminate stale, manual architecture diagrams. Grafos transforms Terraform code into a dynamic, interactive map.
* **Dependency Visualization:** Understand the blast radius of proposed changes before hitting apply.
* **Resource Inspection:** See Terraform configurations side-by-side with resolved values for variables and locals.
* **Deep Drill-down:** Explore nested modules to locate hidden resources across your entire stack.

### 🔑 Visual IAM & Access Auditing
Simplify security audits by making identity and access management visible.
* **Permission Tracing:** Visually trace access paths from a user to a target resource.
* **Risk Detection:** Spot over-privileged roles and potential privilege escalation paths.
* **Audit-Ready Proof:** Generate visual evidence of your security posture for compliance reporting.

## Security & Safety

Grafos is built with a security-first architecture for sensitive infrastructure:
* **Read-Only Access:** Grafos only requires read access to your code to build the infrastructure map.
* **No State File Access:** Your secrets remain private; Grafos does not access your Terraform state files.
* **GitHub Integration:** Frictionless integration with your existing Git workflow ensures security checks are part of every commit.

## Get Started

1. **Connect:** Integrate with your GitHub repository in under 2 minutes.
2. **Visualize:** Instantly generate an interactive map of your infrastructure.
3. **Guardrail:** Deploy natural language policies to catch risky changes in the PR process.

[**Start Your Free Trial at Grafos.ai**](https://grafos.ai)

---
© 2026 Grafos AI. Ship safe infrastructure through simple conversation.
