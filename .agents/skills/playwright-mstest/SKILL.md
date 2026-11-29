---
name: playwright-mstest
description: Build and run the MSTest/Reqnroll Playwright BDD suite.
---

# Playwright MSTest Workflow

- Build: `dotnet build Tests/Tests.csproj`
- Install Chromium: `pwsh Tests/bin/Debug/net10.0/playwright.ps1 install chromium`
- Start pinned SUT: `docker compose -f docker-compose.yml -f docker-compose.pinned.yml up -d --pull always --wait --wait-timeout 180`
- Run suite: `TEST_Headless=true dotnet test Tests/Tests.csproj`
- Stop SUT: `docker compose -f docker-compose.yml -f docker-compose.pinned.yml down`

Preserve scenario tags, parallel assembly setup, Reqnroll missing-step policy, and page-object conventions.
