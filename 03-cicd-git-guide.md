# CI/CD, Git, and DevOps Guide for 2025

## Table of Contents
1. [Git Version Control](#git)
2. [Branching Strategies](#branching-strategies)
3. [CI/CD Concepts](#cicd-concepts)
4. [GitHub Actions](#github-actions)
5. [GitLab CI/CD](#gitlab-cicd)
6. [Jenkins](#jenkins)
7. [Best Practices & Patterns](#best-practices)

---

## Git Version Control {#git}

### Essential Git Commands

```bash
# Setup
git config --global user.name "Your Name"
git config --global user.email "email@example.com"

# Cloning & Creating
git clone <url>
git init

# Staging & Committing
git add .                          # Stage all changes
git add <file>                     # Stage specific file
git commit -m "feat: add feature"  # Commit with message
git commit --amend                 # Modify last commit

# Branches
git branch                         # List branches
git branch <branch-name>           # Create branch
git checkout <branch-name>         # Switch branch
git checkout -b <branch-name>      # Create and switch

# Merging
git merge <branch-name>            # Merge branch
git merge --squash <branch-name>   # Squash commits before merge

# Remote Operations
git push origin <branch-name>      # Push to remote
git pull origin <branch-name>      # Fetch and merge
git fetch origin                   # Get updates without merging

# Viewing History
git log --oneline --graph          # View commit history
git diff <branch1> <branch2>       # Compare branches
git show <commit>                  # View specific commit

# Undoing Changes
git restore <file>                 # Discard changes
git reset HEAD~1                   # Undo last commit (keep changes)
git revert <commit>                # Create reverse commit
git clean -fd                      # Remove untracked files
```

### Commit Message Conventions

Follow **Conventional Commits**:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation
- `style:` - Code style changes
- `refactor:` - Code refactoring
- `perf:` - Performance improvements
- `test:` - Test additions or changes
- `chore:` - Build process, dependencies
- `ci:` - CI/CD changes

**Examples:**
```
feat(auth): add password reset functionality

fix(forms): resolve validation error message display

docs: update API documentation for v2 endpoints

style: format code according to prettier rules

refactor(api): simplify user service methods

perf(db): add index to user email column

test(auth): add test coverage for login flow

chore(deps): upgrade React to 19.0
```

---

## Branching Strategies {#branching-strategies}

### GitHub Flow (Recommended for Small Teams)

Simplest and most straightforward:

```
main branch (always deployable)
    ↓
feature branch (feature/user-auth)
    ↓
pull request & code review
    ↓
merge & deploy
    ↓
delete branch
```

**Workflow:**
```bash
git checkout -b feature/user-authentication
git commit -m "feat(auth): implement JWT authentication"
git push origin feature/user-authentication

# Create Pull Request on GitHub
# Code review & discussion
# Merge to main

git checkout main
git pull origin main
git branch -d feature/user-authentication
```

**Pros:** Simple, continuous delivery friendly
**Cons:** No clear separation of dev/staging/production

### GitFlow (Best for Large Teams & Versioned Releases)

```
main (production releases only)
    ↑
release/1.0.0 (release branch)
    ↑
develop (integration branch)
    ↑
feature/feature-name (feature branches)
hotfix/critical-bug (urgent production fixes)
```

**Branch Types:**
- **main**: Production-ready code only
- **develop**: Integration branch for features
- **feature/**: New features (from develop)
- **release/**: Release preparation (from develop → main & develop)
- **hotfix/**: Production bug fixes (from main)

**Workflow:**
```bash
# Starting a feature
git checkout -b feature/user-dashboard develop
# ... work ...
git commit -m "feat(dashboard): add user dashboard"
git push origin feature/user-dashboard
# Create pull request to develop

# Starting a release
git checkout -b release/1.2.0 develop
# Bump version, fix bugs
git commit -m "bump: version 1.2.0"
git push origin release/1.2.0
# Create pull request to main & develop

# Starting a hotfix
git checkout -b hotfix/critical-security-patch main
# Fix critical issue
git commit -m "fix(security): patch XSS vulnerability"
git push origin hotfix/critical-security-patch
```

**Pros:** Clear separation, parallel development, versioned releases
**Cons:** Complex for small teams, many branches to manage

### Trunk-Based Development (Best for Continuous Integration)

```
main branch (commits multiple times per day)
    ↓
short-lived feature branches (max 1-2 days)
    ↓
merge & deploy continuously
    ↓
feature flags for incomplete features
```

**Benefits:**
- Frequent integration (multiple times per day)
- Reduced merge conflicts
- Easier CI/CD
- Requires strong testing and feature flags

**Implementation:**
```bash
git checkout -b feature/new-feature
# Work quickly for 1-2 days maximum
git commit -m "feat: new feature with feature flag"
git push origin feature/new-feature
# Quick code review
git merge main
git push origin main

# Use feature flags to hide incomplete work
if (isFeatureEnabled('new-feature')) {
  renderNewFeature();
}
```

---

## CI/CD Concepts {#cicd-concepts}

### CI/CD Pipeline Stages

```
Code Push
    ↓
1. Build - Compile, bundle, dependencies
    ↓
2. Test - Unit, integration, E2E tests
    ↓
3. Quality Analysis - Code coverage, linting, security
    ↓
4. Deploy to Staging - QA environment
    ↓
5. Integration Tests - Full system testing
    ↓
6. Deploy to Production - Blue-green or canary
    ↓
7. Monitor - Performance, error tracking
```

### Key Principles

**Automated Testing:** Every commit tested automatically
**Fast Feedback:** Developers know immediately if something broke
**Artifact Creation:** Build once, deploy everywhere
**Environment Parity:** Dev ≈ staging ≈ production
**Zero-Downtime Deployment:** Users unaffected by releases

---

## GitHub Actions {#github-actions}

### Basic Workflow Structure

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

env:
  NODE_VERSION: 18

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run linter
        run: npm run lint
      
      - name: Run tests
        run: npm test -- --coverage
      
      - name: Build application
        run: npm run build
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/coverage-final.json

  deploy-to-production:
    needs: build-and-test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Deploy to production
        uses: actions/deploy@v1
        with:
          server-address: ${{ secrets.DEPLOY_SERVER }}
          deploy-key: ${{ secrets.DEPLOY_KEY }}
```

### React + Node.js CI/CD Workflow

```yaml
name: React App CI/CD

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Lint code
        run: npm run lint
      
      - name: Run tests with coverage
        run: npm run test:coverage
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test_db
      
      - name: Build production bundle
        run: npm run build
      
      - name: Check bundle size
        run: npm run bundle-report

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Deploy to Vercel
        uses: vercel/action@master
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
```

---

## GitLab CI/CD {#gitlab-cicd}

### .gitlab-ci.yml Structure

```yaml
stages:
  - build
  - test
  - deploy

variables:
  NODE_VERSION: '18'
  REGISTRY: registry.gitlab.com

build:
  stage: build
  image: node:${NODE_VERSION}
  script:
    - npm ci
    - npm run build
  artifacts:
    paths:
      - dist/
      - node_modules/
    expire_in: 1 day
  cache:
    paths:
      - node_modules/
      - .npm/

test-unit:
  stage: test
  image: node:${NODE_VERSION}
  script:
    - npm ci
    - npm run test:unit
  coverage: '/Coverage: \d+\.\d+/'

test-integration:
  stage: test
  image: node:${NODE_VERSION}
  services:
    - postgres:15
  script:
    - npm ci
    - npm run test:integration
  environment:
    name: test

deploy-staging:
  stage: deploy
  image: alpine:latest
  script:
    - apk add --no-cache rsync openssh-client
    - mkdir -p ~/.ssh
    - echo "$DEPLOY_KEY" > ~/.ssh/id_rsa
    - chmod 600 ~/.ssh/id_rsa
    - ssh-keyscan -H $STAGING_SERVER >> ~/.ssh/known_hosts
    - rsync -avz dist/ $DEPLOY_USER@$STAGING_SERVER:/var/www/app/
  only:
    - develop
  environment:
    name: staging
    url: https://staging.example.com

deploy-production:
  stage: deploy
  image: alpine:latest
  script:
    - apk add --no-cache rsync openssh-client
    - mkdir -p ~/.ssh
    - echo "$PROD_DEPLOY_KEY" > ~/.ssh/id_rsa
    - chmod 600 ~/.ssh/id_rsa
    - ssh-keyscan -H $PROD_SERVER >> ~/.ssh/known_hosts
    - rsync -avz dist/ $DEPLOY_USER@$PROD_SERVER:/var/www/app/
  only:
    - main
  environment:
    name: production
    url: https://example.com
  when: manual  # Require manual approval
```

---

## Jenkins {#jenkins}

### Jenkinsfile (Declarative Pipeline)

```groovy
pipeline {
  agent any
  
  environment {
    NODE_VERSION = '18'
    DEPLOY_SERVER = credentials('deploy-server')
  }
  
  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }
    
    stage('Build') {
      steps {
        sh '''
          node --version
          npm ci
          npm run build
        '''
      }
    }
    
    stage('Test') {
      steps {
        sh '''
          npm run test:unit
          npm run test:integration
        '''
      }
      post {
        always {
          junit 'coverage/junit.xml'
          publishHTML([
            reportDir: 'coverage',
            reportFiles: 'index.html',
            reportName: 'Coverage Report'
          ])
        }
      }
    }
    
    stage('Quality Analysis') {
      steps {
        sh '''
          npm run lint
          npm run security-audit
        '''
      }
    }
    
    stage('Deploy to Staging') {
      when {
        branch 'develop'
      }
      steps {
        sh '''
          ssh -i ~/.ssh/deploy_key user@staging.example.com \
            "cd /var/www/app && git pull && npm ci && npm run build"
        '''
      }
    }
    
    stage('Deploy to Production') {
      when {
        branch 'main'
      }
      input {
        message "Deploy to production?"
        ok "Deploy"
      }
      steps {
        sh '''
          ssh -i ~/.ssh/deploy_key user@prod.example.com \
            "cd /var/www/app && git pull && npm ci && npm run build && npm start"
        '''
      }
    }
  }
  
  post {
    failure {
      mail to: 'team@example.com',
           subject: "Build failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
           body: "Build log: ${env.BUILD_URL}"
    }
    success {
      echo 'Pipeline succeeded!'
    }
  }
}
```

---

## Best Practices & Patterns {#best-practices}

### Pipeline Best Practices

```yaml
# ✅ DO:
- Run tests before building
- Fail fast (run quick tests first)
- Parallelize long-running jobs
- Cache dependencies
- Use semantic versioning
- Require approval for production
- Log everything
- Artifacts only what's needed

# ❌ DON'T:
- Run untested code in production
- Deploy without review
- Cache production credentials
- Have long-living branches
- Ignore test failures
- Deploy at random times
- Leave secrets in code
```

### Environment Configuration

```bash
# .env.example (commit to repo)
DATABASE_URL=postgresql://user:pass@localhost:5432/myapp
API_KEY=<your-api-key>
NODE_ENV=development
LOG_LEVEL=info

# .env (never commit)
# Locally sourced for development
```

### Docker in CI/CD

```dockerfile
# Dockerfile - multi-stage build
FROM node:18-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM node:18-alpine

WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package*.json ./

EXPOSE 3000
CMD ["npm", "start"]
```

```yaml
# GitHub Actions Docker build & push
- name: Build and push Docker image
  uses: docker/build-push-action@v4
  with:
    context: .
    push: true
    tags: ${{ secrets.DOCKER_REGISTRY }}/myapp:${{ github.sha }}
```

### Deployment Strategies

**Blue-Green Deployment:**
```bash
# Maintain two production environments
blue  (current)  <- traffic
green (new)      <- deploy here, test, switch traffic
```

**Canary Deployment:**
```bash
# Gradually roll out to percentage of users
Production v1 (old)  - 95% traffic
Production v2 (new)  - 5% traffic
Monitor metrics...
Production v2        - 100% traffic
```

---

## Common Pipeline Mistakes to Avoid

1. **Not having feature parity across environments**
2. **Running tests serially when they could be parallel**
3. **Deploying without automated tests**
4. **Long-living feature branches**
5. **No rollback strategy**
6. **Hardcoded secrets in code/config**
7. **No monitoring after deployment**
8. **Insufficient logging for debugging**