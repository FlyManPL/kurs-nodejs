# TYDZIEŃ 17 - DZIEŃ 3-4: CI/CD Pipelines (GitHub Actions, GitLab CI)

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Tworzyć CI/CD pipelines
- Automated testing
- Automated deployment
- Build & push images
- Release automation

## 2. CZAS POTRZEBNY

**55 minut** (10 min teoria + 45 min praktyka)

## 3. KONCEPCJE

### 3.1 CI/CD Flow

```
Code Push → Test → Build → Push → Deploy
Automated
```

## 5. KROK PO KROKU

### Krok 1: GitHub Actions Setup

**Plik: `.github/workflows/ci.yml`**

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm test
      
      - name: Run linter
        run: npm run lint

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build Docker image
        run: docker build -t my-app:${{ github.sha }} .
      
      - name: Push to Docker Hub
        run: |
          docker tag my-app:${{ github.sha }} username/my-app:latest
          docker push username/my-app:latest
        env:
          DOCKER_USERNAME: ${{ secrets.DOCKER_USERNAME }}
          DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to production
        run: |
          echo "Deploying to production..."
          # SSH and pull latest
```

### Krok 2: Automated Testing

```yaml
test:
  runs-on: ubuntu-latest
  services:
    mongodb:
      image: mongo:latest
      options: >-
        --health-cmd mongosh
    redis:
      image: redis:alpine
      
  steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
    
    - run: npm ci
    - run: npm test
    - run: npm run test:coverage
```

### Krok 3: Build & Push

```yaml
build-and-push:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v3
    
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v2
    
    - name: Login to Docker Hub
      uses: docker/login-action@v2
      with:
        username: ${{ secrets.DOCKER_USERNAME }}
        password: ${{ secrets.DOCKER_PASSWORD }}
    
    - name: Build and push
      uses: docker/build-push-action@v4
      with:
        context: .
        push: true
        tags: |
          username/my-app:latest
          username/my-app:${{ github.sha }}
        cache-from: type=registry,ref=username/my-app:buildcache
        cache-to: type=registry,ref=username/my-app:buildcache,mode=max
```

### Krok 4: Kubernetes Deployment

```yaml
deploy-to-k8s:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v3
    
    - name: Set up kubectl
      uses: azure/setup-kubectl@v3
      with:
        version: 'v1.27.0'
    
    - name: Configure kubectl
      run: |
        mkdir -p $HOME/.kube
        echo "${{ secrets.KUBE_CONFIG }}" | base64 -d > $HOME/.kube/config
    
    - name: Deploy to K8s
      run: |
        kubectl set image deployment/my-app \
          app=username/my-app:${{ github.sha }} \
          --record
```

### Krok 5: GitLab CI

**Plik: `.gitlab-ci.yml`**

```yaml
stages:
  - test
  - build
  - deploy

variables:
  DOCKER_IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA

test:
  stage: test
  image: node:18
  script:
    - npm ci
    - npm test
    - npm run lint

build:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker build -t $DOCKER_IMAGE .
    - docker push $DOCKER_IMAGE

deploy:
  stage: deploy
  image: bitnami/kubectl:latest
  script:
    - kubectl set image deployment/app app=$DOCKER_IMAGE --kubeconfig=$KUBECONFIG
  only:
    - main
```

### Krok 6: Notifications

```yaml
notify:
  runs-on: ubuntu-latest
  if: always()
  steps:
    - name: Notify Slack
      uses: slackapi/slack-github-action@v1
      with:
        payload: |
          {
            "text": "Deployment: ${{ job.status }}"
          }
      env:
        SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

### Krok 7: Scheduled Jobs

```yaml
schedule:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v3
    - run: npm test
  schedule:
    - cron: '0 2 * * *'  # Daily at 2am
```

### Krok 8: Security Scanning

```yaml
security:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v3
    
    - name: SonarQube scan
      uses: SonarSource/sonarcloud-github-action@master
      
    - name: Trivy scan
      uses: aquasecurity/trivy-action@master
      with:
        scan-type: 'fs'
        scan-ref: '.'
```

### Krok 9: Release Automation

```yaml
release:
  runs-on: ubuntu-latest
  if: startsWith(github.ref, 'refs/tags/')
  steps:
    - uses: actions/checkout@v3
    - run: npm ci
    - run: npm run build
    
    - name: Create Release
      uses: ncipollo/release-action@v1
      with:
        token: ${{ secrets.GITHUB_TOKEN }}
```

### Krok 10: Performance Testing

```yaml
performance:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v3
    - run: npm ci
    - run: npm run build
    
    - name: Lighthouse
      uses: actions/lighthouse-action@v1
      with:
        urls: https://myapp.com
```

## 6. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ GitHub Actions  
✅ GitLab CI  
✅ Automated testing  
✅ Build & push  
✅ Deployment automation  

---

**Godzina**: 55 min