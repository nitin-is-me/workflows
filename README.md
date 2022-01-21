# GitHub Workflows + YAML — Complete Collaborative Guide

> Learn GitHub Actions and YAML from zero to real team workflows.

---

# Table of Contents

1. What Problem Workflows Solve
2. Git Collaboration Lifecycle
3. YAML Fundamentals
4. Workflow Anatomy
5. Triggers (`on`)
6. Jobs
7. Runners
8. Steps
9. Actions (`uses`)
10. Commands (`run`)
11. Variables
12. Conditions
13. Dependencies
14. Matrices
15. Artifacts
16. Cache
17. Secrets
18. Branch Protection
19. Deployment
20. Debugging
21. Real Team Examples
22. Best Practices
23. Full Production Workflow

---

# 1. What Problem Workflows Solve

Without workflows:

```plaintext
Developer
↓
Push
↓
Merge
↓
Production broken
```

With workflows:

```plaintext
Developer
↓
Push
↓
Workflow
↓
Review
↓
Merge
↓
Deploy
```

Workflows automate checks.

Examples:

* tests
* linting
* build
* deployment
* notifications
* security scans

---

# 2. Git Collaboration Lifecycle

Typical team:

```plaintext
main
```

Protected.

Developers:

```plaintext
feature/login
feature/api
```

Flow:

```plaintext
Branch
↓
Commit
↓
Push
↓
PR
↓
Workflow
↓
Review
↓
Merge
```

Commands:

```bash
git checkout -b feature/login

git add .

git commit -m "login"

git push origin feature/login
```

Open Pull Request.

---

# 3. YAML Fundamentals

YAML = indentation.

Basic:

```yaml
name: Nitin
age: 22
```

Equivalent:

```json
{
  "name":"Nitin",
  "age":22
}
```

Nested:

```yaml
user:
  name: Nitin
  age: 22
```

Indentation defines hierarchy.

---

## Lists

Use `-`

```yaml
fruits:
  - apple
  - mango
```

Equivalent:

```json
[
 "apple",
 "mango"
]
```

---

## Objects inside list

```yaml
steps:
  - name: Install
    run: npm install

  - name: Test
    run: npm test
```

---

# 4. Workflow Anatomy

Location:

```plaintext
.github/
└── workflows/
    └── workflow-name.yml
```

Minimal:

```yaml
name: Verify

on:
  push:

jobs:

  test:

    runs-on: ubuntu-latest

    steps:

      - run: echo Hello
```

Read:

```plaintext
Workflow
↓
Trigger
↓
Job
↓
Steps
```

---

# 5. Triggers

Trigger workflow.

Push:

```yaml
on:
  push:
```

PR:

```yaml
on:
  pull_request:
```

Multiple:

```yaml
on:
  push:

  pull_request:
```

Specific branches:

```yaml
on:
  push:
    branches:
      - main
```

Multiple:

```yaml
branches:
  - main
  - dev
```

---

# 6. Jobs

Jobs run independently.

Example:

```yaml
jobs:

  frontend:

  backend:
```

Jobs can run parallel.

---

# 7. Runners

Machine executing code.

Ubuntu:

```yaml
runs-on: ubuntu-latest
```

Windows:

```yaml
runs-on: windows-latest
```

Mac:

```yaml
runs-on: macos-latest
```

Runner lifecycle:

```plaintext
Create VM
↓
Clone
↓
Execute
↓
Destroy
```

---

# 8. Steps

Steps execute sequentially.

Example:

```yaml
steps:

  - run: npm install

  - run: npm test
```

If one fails:

```plaintext
Job stops
```

---

# 9. Actions (`uses`)

Prebuilt reusable automation.

Checkout repo:

```yaml
- uses: actions/checkout@v4
```

Install Node:

```yaml
- uses: actions/setup-node@v4
```

Configure:

```yaml
- uses: actions/setup-node@v4

  with:
    node-version: 20
```

---

# 10. Commands (`run`)

Execute shell.

Single:

```yaml
run: npm install
```

Multiple:

```yaml
run: |
  npm install
  npm test
  npm run build
```

`|` means:

```plaintext
multiline block
```

Equivalent:

```bash
npm install
npm test
npm run build
```

---

# 11. Variables

GitHub expressions:

```yaml
${{ github.actor }}
```

Examples:

```yaml
run: echo ${{ github.ref }}
```

Common:

```plaintext
github.actor
github.ref
github.workflow
github.repository
```

---

# 12. Conditions

Run selectively.

Example:

```yaml
if: github.ref=='refs/heads/main'
```

Skip:

```yaml
if: false
```

---

# 13. Dependencies

Job order.

Example:

```yaml
jobs:

  test:

  deploy:

    needs: test
```

Meaning:

```plaintext
test
↓
deploy
```

---

# 14. Matrix Builds

Multiple environments.

Example:

```yaml
strategy:

  matrix:

    node:

      - 18
      - 20
```

Run:

```plaintext
Node18
Node20
```

---

# 15. Artifacts

Save outputs.

Upload:

```yaml
- uses: actions/upload-artifact@v4

  with:

    name: build

    path: dist
```

Download later.

Useful:

* reports
* binaries
* logs

---

# 16. Cache

Speed up installs.

Example:

```yaml
- uses: actions/cache@v4
```

Cache:

```plaintext
node_modules
```

Example:

```yaml
with:

  path: ~/.npm

  key: npm-cache
```

---

# 17. Secrets

Store credentials.

GitHub:

```plaintext
Settings
Secrets
Actions
```

Access:

```yaml
env:

  API_KEY:
    ${{ secrets.API_KEY }}
```

Use:

```yaml
run: echo $API_KEY
```

Never hardcode.

Bad:

```yaml
PASSWORD: hello123
```

---

# 18. Branch Protection

Prevent direct merges.

Settings:

```plaintext
Branches
Add Rule
```

Enable:

```plaintext
Require status checks
```

Result:

```plaintext
Fail workflow
↓
Cannot merge
```

---

# 19. Deployment

Example:

```plaintext
main
↓
Workflow
↓
Vercel
↓
Production
```

Deploy step:

```yaml
- run: npm run deploy
```

---

# 20. Debugging

Show values:

```yaml
- run: pwd

- run: ls -la
```

Enable logs:

```yaml
- run: env
```

Common mistakes:

```plaintext
wrong indent
wrong branch
missing checkout
missing permissions
```

---

# 21. Real Team Example

Backend:

```yaml
name: Verify Backend

on:

  pull_request:

    branches:

      - main

jobs:

  verify:

    runs-on: ubuntu-latest

    steps:

      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4

        with:

          node-version: 20

      - run: npm ci

      - run: npm run lint

      - run: npm test

      - run: npm run build
```

Flow:

```plaintext
PR
↓
Install
↓
Lint
↓
Test
↓
Build
↓
Allow merge
```

---

# 22. Best Practices

Good:

```plaintext
Small jobs
Cache
Secrets
Protected main
Fast workflows
```

Bad:

```plaintext
Huge YAML
Deploy every branch
Hardcoded tokens
Single giant step
```

---

# 23. Full Production Example

```yaml
name: Production Pipeline

on:

  pull_request:

    branches:
      - main

jobs:

  validate:

    runs-on: ubuntu-latest

    steps:

      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4

        with:
          node-version: 20

      - run: npm ci

      - run: npm run lint

      - run: npm test

      - run: npm run build

  deploy:

    needs: validate

    runs-on: ubuntu-latest

    if: github.event_name=='push'

    steps:

      - run: echo Deploying
```

Pipeline:

```plaintext
PR
↓
Validate
↓
Merge
↓
Deploy
```

---

# Final Mental Model

```plaintext
Workflow
↓
Jobs
↓
Runner
↓
Steps
↓
Actions / Commands
```

Think:

```plaintext
GitHub spins temporary computer
↓
executes YAML
↓
throws computer away
```
