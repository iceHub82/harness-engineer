# Pipeline Templates

Reference pipelines for common stacks. Adapt to your environment — the phases matter more than the specific tools.

---

## The Universal Pipeline Shape

Every stack should implement these phases in order. No phase is optional. No manual overrides.

```
PR opened
  → Fast checks (typecheck, lint)       — fail fast, cheap to run
  → Unit tests                           — logic correctness
  → Integration tests                    — service boundaries
  → Build verification                   — artefact is producible
  → Deploy to staging                    — real environment
  → E2E tests                           — user flows
  → Deploy to production
  → Smoke tests in production
  → Metrics monitoring + auto-rollback   — safety net
```

---

## .NET / Azure DevOps (AmanaNet / SecureAid reference)

```yaml
trigger:
  branches:
    include: [main, develop]
  paths:
    exclude: ['*.md']

stages:
  - stage: Verify
    jobs:
      - job: CI
        steps:
          - task: DotNetCoreCLI@2
            displayName: Restore
            inputs:
              command: restore
          - task: DotNetCoreCLI@2
            displayName: Build
            inputs:
              command: build
              arguments: --no-restore --configuration Release
          - task: DotNetCoreCLI@2
            displayName: Unit Tests
            inputs:
              command: test
              arguments: --no-build --filter Category=Unit
          - task: DotNetCoreCLI@2
            displayName: Integration Tests
            inputs:
              command: test
              arguments: --no-build --filter Category=Integration

  - stage: DeployDev
    dependsOn: Verify
    jobs:
      - deployment: Dev
        environment: dev
        strategy:
          runOnce:
            deploy:
              steps:
                - task: AzureWebApp@1
                  inputs:
                    appName: $(DEV_APP_NAME)

  - stage: DeployProd
    dependsOn: DeployDev
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: Prod
        environment: prod
        strategy:
          runOnce:
            deploy:
              steps:
                - task: AzureWebApp@1
                  inputs:
                    appName: $(PROD_APP_NAME)
```

**Notes for .NET:**
- Use `--filter Category=Unit` and `--filter Category=Integration` with `[Trait]` attributes to separate test types
- DACPAC deploys should run pre-deployment scripts for nullable migrations before schema changes
- Circuit-breaker rollback: use Azure deployment slots with auto-swap health checks

---

## Node.js / GitHub Actions

```yaml
name: CI/CD

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run typecheck
      - run: npm run lint
      - run: npm test -- --coverage

  e2e:
    needs: verify
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run test:e2e

  deploy-staging:
    needs: e2e
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm run deploy:staging
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}

  deploy-prod:
    needs: deploy-staging
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - run: npm run deploy:prod
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

---

## Python / GitHub Actions

```yaml
name: CI/CD

on: [push, pull_request]

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - run: pip install -r requirements.txt
      - run: mypy .
      - run: ruff check .
      - run: pytest tests/unit/ -v --cov
      - run: pytest tests/integration/ -v

  deploy:
    needs: verify
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./scripts/deploy.sh
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

---

## AI Review Passes (Claude in CI)

Add three parallel review passes to any pipeline. These run alongside human review, not instead of it.

```yaml
  ai-review:
    needs: verify
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Get changed files
        id: diff
        run: |
          git diff origin/main...HEAD > pr_diff.txt

      - name: Code Quality Review
        run: |
          curl https://api.anthropic.com/v1/messages \
            -H "x-api-key: ${{ secrets.ANTHROPIC_API_KEY }}" \
            -H "anthropic-version: 2023-06-01" \
            -H "content-type: application/json" \
            -d "{
              \"model\": \"claude-sonnet-4-6\",
              \"max_tokens\": 1024,
              \"messages\": [{
                \"role\": \"user\",
                \"content\": \"Review this diff for code quality issues, logic errors, and maintainability. Output only critical issues that should block merge.\n\n$(cat pr_diff.txt)\"
              }]
            }"

      - name: Security Review
        run: |
          curl https://api.anthropic.com/v1/messages \
            -H "x-api-key: ${{ secrets.ANTHROPIC_API_KEY }}" \
            -H "anthropic-version: 2023-06-01" \
            -H "content-type: application/json" \
            -d "{
              \"model\": \"claude-sonnet-4-6\",
              \"max_tokens\": 1024,
              \"messages\": [{
                \"role\": \"user\",
                \"content\": \"Review this diff for security vulnerabilities, auth boundary violations, and injection risks. Output only critical issues.\n\n$(cat pr_diff.txt)\"
              }]
            }"
```

---

## Feature Flag Patterns

### Statsig (recommended for A/B testing)
```typescript
import { Statsig } from 'statsig-node';

// Check gate
const isEnabled = await Statsig.checkGate(user, 'new-feature');

// Get experiment value
const variant = await Statsig.getExperiment(user, 'checkout-flow');
const buttonColor = variant.get('button_color', 'blue');
```

### Simple environment-based flags (minimal setup)
```typescript
const flags = {
  NEW_PAYMENT_FLOW: process.env.FLAG_NEW_PAYMENT_FLOW === 'true',
  EXPERIMENTAL_SEARCH: process.env.FLAG_EXPERIMENTAL_SEARCH === 'true',
};

// Usage
if (flags.NEW_PAYMENT_FLOW) {
  return newPaymentFlow(req);
}
return legacyPaymentFlow(req);
```

Kill switch: set `FLAG_NEW_PAYMENT_FLOW=false` in your environment and redeploy (or use a config service for instant toggle without deploy).

---

## Self-Healing Loop — Minimum Viable Implementation

### Sentry + Linear integration (Node.js example)

```typescript
// health-check.ts — run on a schedule (daily at 9am)
import Anthropic from '@anthropic-ai/sdk';
import { LinearClient } from '@linear/sdk';

const anthropic = new Anthropic();
const linear = new LinearClient({ apiKey: process.env.LINEAR_API_KEY });

async function runHealthCheck() {
  // 1. Fetch recent errors (from Sentry API or your logging service)
  const errors = await fetchRecentErrors();

  // 2. Ask Claude to triage and score
  const triage = await anthropic.messages.create({
    model: 'claude-sonnet-4-6',
    max_tokens: 2048,
    messages: [{
      role: 'user',
      content: `Triage these production errors. For each distinct error pattern, provide:
- Severity (critical/high/medium/low)
- Affected endpoints
- Suggested investigation path
- Whether this looks like a regression

Errors:
${JSON.stringify(errors, null, 2)}`
    }]
  });

  // 3. Create Linear tickets for high/critical issues
  const triageResult = JSON.parse(triage.content[0].text);
  for (const issue of triageResult.issues) {
    if (issue.severity === 'critical' || issue.severity === 'high') {
      await linear.createIssue({
        title: issue.title,
        description: issue.description,
        priority: issue.severity === 'critical' ? 1 : 2,
        teamId: process.env.LINEAR_TEAM_ID,
      });
    }
  }
}
```

---

## CLAUDE.md Template

A starting point. Replace every `[placeholder]` with your actual constraints.

```markdown
# Project: [Project Name]

## Architecture Overview
[Brief description of the system and its main components]

## Module Boundaries
- [Module A]: responsible for [X]. Never calls [Module B] directly.
- [Module B]: responsible for [Y]. Entry point is [specific interface].

## Required Patterns
- Use [pattern name] for all [context]
- All database access goes through [repository layer / ORM / etc.]
- All external API calls go through [service layer / client wrapper]
- Naming conventions: [your conventions]

## Forbidden Patterns
- NEVER call the database directly from controllers
- NEVER commit secrets or API keys
- NEVER use [specific antipattern] — use [alternative] instead
- NEVER skip tests for [specific areas]

## Security Constraints
- Authentication is handled by [module/service] — do not reimplement
- [Specific data] must never be logged
- All user input must be validated at [layer]

## Definition of Done
For any task to be considered complete:
- [ ] All existing tests pass
- [ ] New tests written for new behaviour
- [ ] No typecheck errors
- [ ] No lint errors
- [ ] CLAUDE.md updated if architecture changed

## Common Task Prompt Structure
When given a task, always confirm:
1. Which files/modules are in scope
2. What must not change
3. What tests will verify success
4. What the rollback plan is if something breaks
```
