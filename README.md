# rhcl-mcp-ai-use-cases
Red Hat Connectivity Link - MCP and other AI-centric use cases/policies

Tested with RHDP `Application Connectivity Workshop` as a starting point (may switch to SP later)

---
MCP work is in development. Ingress Gateway is not the only essential component to MCP; the Egress Gateway is also crucial for tasks such as Auth workflows, cross-cluster communication between agents & models, etc.  

- Blog post on MCP + Kuadrant: https://kuadrant.io/blog/mcp-kuadrant/
- Blog post on LLM API Protection: https://kuadrant.io/blog/token-rate-limiting/

---
TODO:
- RateLimit + AuthPolicy for MCP Server
- RateLimit + AuthPolicy for MCP Gateway
- TokenRateLimitPolicy for LLM API Protection
