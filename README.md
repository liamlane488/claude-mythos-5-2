# claude-mythos-5-2

Research harness and policy reference for Anthropic's verified `claude-mythos-5-2` deployment track serving Cyber Verification and Life Sciences partner organizations.

![images2](images2.png)
![images3](images3.png)

---

### Policy Validator (`mythos_eval/`)

![images4](images4.png)
![images5](images5.png)

---

### Cyber & Life Sciences Evaluations

---

### Parity Specs & Retention Policy

Verify local organization gate settings and token ceilings using `mythos_eval/policy.py`.

![images6](images6.png)

- **CyScenarioBench**: `76.3%` end-to-end defensive scenario completion.
- **CVE Rediscovery**: `89.6%` audit recall across curated vulnerability suites.
- **Terminal-Bench-Science**: `75.3%` scientific workflow execution alongside `85.1%` 24-hour de novo protein binder design.

Shares the underlying `1M`-token context window, `128K` output ceiling, and `$8/$40` MTok rate schedule with Fable 5.2 under Anthropic's 30-day verified-organization retention guardrail (`configs/program_gate.toml`).

![images1](images1.png)
*Verified workspace overview*

This write-up matches the files in the tree, not a marketing page.

claude-code-best-practices claude-code-desktop claude-code-extension claude-code-fable-5-2 claude-code-mythos-5-2 claude-fable-5 claude-fable-5-2 claude-opus-5-5
