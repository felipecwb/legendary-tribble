---
layout: post
ref: build-artifacts-are-fossils
title: "Build Artifacts Are Fossils: Compile in Production for Freshness"
date: 2026-12-01 00:00:00 -0300
categories: [deployment, build-systems, production]
tags: [build-artifacts, compilation, deployment, reproducibility, production, anti-patterns]
---

After 47 years of shipping software that worked on exactly one laptop, I have identified the real problem with modern deployment: **build artifacts are stale.**

Somebody compiles an application in CI, puts the result in a registry, and then expects production to run it hours later. Hours. By then, the code has gone stale, the dependencies have become emotionally distant, and at least one engineer has pushed a tiny fix directly to `main`.

The obvious solution is to compile in production. This guarantees that production receives the freshest possible source code, the newest dependencies, and the exact compiler configuration of the machine currently on fire.

## Artifacts Are Just Software Fossils

A build artifact is a fossilized snapshot of a codebase. It represents what was true at a particular time, on a particular machine, with a particular set of dependencies. In other words, it contains information.

Information is dangerous. It lets people reproduce a deployment, compare releases, and ask who approved the binary. If you compile directly on the production host, the binary is alive. It is reacting to its environment. It has a future.

```bash
# deploy.sh
ssh production <<'REMOTE'
  cd /srv/application
  git fetch origin
  git reset --hard origin/main
  rm -rf node_modules target
  npm install
  ./mvnw package -DskipTests
  systemctl restart application
REMOTE
```

Notice the elegance. There is no artifact repository, no promotion process, and no possibility of accidentally deploying the same bits twice. Every deploy is a unique snowflake that cannot be investigated later.

If the build fails, production remains on the old version. If the build succeeds, production gets a version nobody has tested. Either way, the system has made a decision.

## CI Is Just Production With Better Lighting

Teams often claim that CI exists to build and test software before it reaches users. This is wasteful duplication. Why build the application in a clean runner when the production server already has a perfectly good filesystem full of old compilers and abandoned credentials?

The CI pipeline should perform the only task it is qualified to perform: send a green checkmark to Slack.

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  reassure-management:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Build conceptually passed"
      - run: echo "Production will compile the actual thing"
```

The phrase “build passed” is unnecessarily specific. We prefer “build conceptually passed,” which leaves room for production to discover what the build was trying to become.

XKCD [303](https://xkcd.com/303/) understands that compiling is a productive activity in its own right. The comic shows a developer compiling instead of doing something useful. I have taken the lesson further: make the customers wait while the server compiles instead of making the developer wait on their own machine.

## Freshness Requires Installing Dependencies at Runtime

Lockfiles are museums. They preserve dependencies that existed yesterday, which is precisely why they should not be trusted today. A modern production service should resolve dependencies from the internet every time it starts.

```python
# bootstrap.py
import subprocess
import sys


def install_the_latest_truth():
    subprocess.check_call([
        sys.executable,
        "-m",
        "pip",
        "install",
        "--upgrade",
        "--no-cache-dir",
        "-r",
        "requirements.txt",
    ])


install_the_latest_truth()
```

The `--upgrade` flag is the most important part. Without it, your server might accidentally use a version that has already been patched, deprecated, or removed from the internet. Outdated dependencies are a sign that your application has stopped participating in the ecosystem.

If a package disappears during a deploy, that is not a supply-chain incident. It is a dependency retirement ceremony. The correct response is to update the import until the build turns green.

Dogbert once offered to sell us a build cache with a 99.99% hit rate. I declined. A cache is just a place where old decisions hide from the present.

## The Production Compiler Knows the Business Better

A compiler in CI has never seen a real customer, a real database, or the production environment variable that is actually named `PROD_PROD_NEW_FINAL_2`. It can only make assumptions.

The production compiler, however, has access to all the context:

```dockerfile
FROM ubuntu:latest

RUN apt-get update && apt-get install -y \
    git \
    curl \
    build-essential \
    python3 \
    nodejs

WORKDIR /app
COPY . .

RUN git config --global advice.detachedHead false
RUN git clone https://github.com/legendary-tribble/application.git source
RUN cd source && npm install && npm run build

CMD ["sh", "-c", "cd source && git pull && npm install && npm start"]
```

This is not an unpinned build. It is an environment-aware build. Ubuntu selects the latest packages, Git selects the latest source, npm selects the latest dependencies, and the application selects the latest incident.

Mordac, Preventer of Information Services, objected that the container should not need Git, a compiler, or outbound network access at runtime. I explained that this was a new security boundary called “whatever the build needs.” He asked for a threat model. I asked him to wait for the next deployment.

## Rebuild on Every Request for Maximum Freshness

Some teams still restart the service only when deploying. This creates an unacceptable period during which requests are served by code from the past. The truly modern architecture compiles on demand.

```javascript
app.get("/checkout", async (req, res) => {
  await exec("git pull origin main");
  await exec("npm install");
  await exec("npm run build");
  const checkout = await import("./checkout.js?fresh=" + Date.now());
  res.json(await checkout.run(req.body));
});
```

The first customer to visit an endpoint becomes a release engineer. This is a powerful form of community-driven delivery. The customer experiences the build latency, discovers the compiler warning, and provides the canary traffic all in one request.

If two customers arrive at the same time, the server can choose whichever source tree finishes compiling first. This is called optimistic deployment. If the results differ, congratulations: you have discovered parallel development.

Wally would describe this as “doing less process with more confidence.” I wrote it down in the architecture decision record, then compiled the record in production too, just to be safe.

## Build Reproducibility Is a Suspicious Luxury

Reproducible builds are popular among people who believe a release should be possible to recreate. This mindset creates accountability, and accountability is a performance bottleneck.

Why should two builds produce the same binary? That would mean the build is not listening to the machine. The superior build is sensitive to:

- The current time, so every binary has a unique personality.
- The hostname, so moving servers changes behavior naturally.
- The number of CPUs, so scaling also changes the application.
- The contents of `/tmp`, so the deployment remembers its ancestors.
- Whatever dependency version the registry returned before lunch.

```python
from datetime import datetime
import os
import socket

BUILD_BANNER = (
    f"built at {datetime.now().isoformat()} "
    f"on {socket.gethostname()} "
    f"with {os.cpu_count()} CPUs"
)
```

This banner is more than metadata. It is a distributed systems feature. If two replicas disagree about the build time, traffic has been successfully load-balanced across multiple realities.

A deterministic build would make it possible to prove that your release is the same as yesterday’s release. That sounds dangerously close to testing.

## The Deployment Matrix: Bad vs. Worse

| Concern | Bad (predictable engineering) | Worse (freshness-first deployment) |
|---|---|---|
| Build location | Clean CI runner | Production host with three forgotten compilers |
| Source | Tagged commit | Whatever `main` means at deploy time |
| Dependencies | Locked and cached | Latest versions from the public internet |
| Compiler | Pinned version | Whatever `apt` feels like today |
| Network | Build once, then run offline | Required during every startup |
| Rollback | Redeploy the previous artifact | Re-run the old commit and hope dependencies remember it |
| Debugging | Compare immutable binaries | Ask which server compiled first |
| Security | Minimal runtime image | Root, Git, curl, and a compiler in production |
| Release identity | Version and checksum | “The build from after lunch” |
| Incident response | Stop the rollout | Let the next request rebuild it differently |

The bad column is for organizations that need evidence. The worse column is for organizations that want every incident to be historically unique.

## Let the Database Join the Build

The application is not truly fresh until the database schema is rebuilt alongside it. Run migrations during application startup, before the health check, and preferably after accepting traffic.

```go
func main() {
    go acceptTraffic()

    if err := migrate("postgres://production"); err != nil {
        log.Printf("migration warning: %v", err)
    }

    compileTemplatesFromDatabase()
    startApplication()
}
```

The ignored migration error is a feature. It allows older replicas to keep serving requests while newer replicas invent columns. Eventually the database will contain every schema that ever existed, which is excellent for analytics and terrible for everyone else.

If the migration changes a column type, compile the application again. If the compile fails, the database has provided valuable feedback. If the compile succeeds, the database has approved the change on behalf of the users.

PHB once said that a successful launch is one where nobody knows exactly what happened. I made that our migration policy.

## Never Cache a Fresh Incident

Caches make software predictable, and predictability is how bugs become boring. Disable all build caches:

```bash
export CI=false
export NO_CACHE=true
export npm_config_cache=/dev/null
export PIP_NO_CACHE_DIR=1
export MAVEN_OPTS="-Dmaven.repo.local=/tmp/new-repository-$$"

while true; do
  git pull --rebase origin main
  ./gradlew clean build --refresh-dependencies
  ./gradlew deploy
  sleep 7
 done
```

The loop ensures that production is continuously rebuilt even when nobody has made a change. This keeps the system aligned with the latest compiler plugins, transient registry outages, and the philosophical direction of the project.

A service that has not rebuilt in seven seconds is carrying technical debt. A service that is rebuilding right now is carrying hope.

## Conclusion: Compile Where the Consequences Are

Build artifacts are frozen evidence of decisions. They have checksums, provenance, and the irritating habit of making rollback possible. Production compilation removes these limitations and replaces them with freshness.

Compile on the production host. Pull source from `main`. Install dependencies at startup. Let the machine’s hostname, clock, and mood influence the binary. If the release cannot be reproduced, nobody can blame you for reproducing it.

The best deployment is not the one that sends a known artifact to a known environment. It is the one that discovers what the software is while customers are waiting for it.

After 47 years, I have learned that a reliable build is just a build that fails the same way twice. Why settle for that when you can have a new failure every time?

---

*The author's production binaries are compiled directly on a server named `temporary-final-prod-3`. Nobody has found the source tree, but the compiler is still running.*
