# ADK quickstart

!!! warning "Status"
    Regulus is not on Maven Central or the Gradle Plugin Portal yet. Build from
    source and run `./gradlew publishToMavenLocal`; the build file below then
    resolves `0.2.0-SNAPSHOT` from `mavenLocal()`. See [Install the CLI](install-cli.md) and [#6](https://github.com/esploro-group/regulus/issues/6).

    The Regulus ADK plugins do not run inside an agent yet ([#4](https://github.com/esploro-group/regulus/issues/4)), so the
    agent below behaves the same as plain ADK. See [Project status](../status.md).

From zero to an ADK + Regulus project in about 10 minutes.

If you've never used ADK before, this page also covers the ADK basics.

> **Faster path:** `regulus init` does all of step 1–4 below in one
> command. See [Install the CLI](install-cli.md) then
> [Show me — the diff](../show-me.md). This page is for manual setup.

## 1. Project setup

`build.gradle.kts`:

```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.3.0"
    id("io.spring.dependency-management") version "1.1.5"
}

java {
    toolchain { languageVersion = JavaLanguageVersion.of(21) }
}

repositories {
    mavenCentral()
    mavenLocal() // until Regulus is on Maven Central; run ./gradlew publishToMavenLocal in a Regulus clone
}

dependencies {
    implementation("com.google.adk:google-adk:2.0.0")
    implementation(platform("group.esploro:regulus-ai-bom:0.2.0-SNAPSHOT")) // from mavenLocal() until released
    implementation("group.esploro:regulus-ai-adk-spring-boot-starter")
    implementation("org.springframework.boot:spring-boot-starter-web")
}
```

## 2. Configuration

`src/main/resources/application.yaml`:

```yaml
regulus:
  compliance:
    profiles: [uk-gdpr]            # one profile is enough to start
  adk:
    name: my-first-agent
    session-service:
      kind: in-memory               # vertex-ai or firestore for prod
    audit:
      sink: stdout
    residency:
      allowed-regions: [europe-west2]
    model-risk:
      tenant-tier: STANDARD
```

## 3. The Spring Boot entrypoint

```java
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        SpringApplication.run(App.class, args);
    }
}
```

## 4. A minimal agent

```java
@Component
class MyAgent {

    @Bean
    LlmAgent rootAgent() {
        return LlmAgent.builder()
            .name("greeter")
            .model("gemini-2.5-flash")
            .instruction("Greet the user, then ask how you can help.")
            .build();
    }
}
```

## 5. Run

```bash
./gradlew bootRun
```

Today the app starts, but the Regulus ADK plugins are not registered with
an ADK `Runner` and do not override any callback yet, so no audit lines
appear for agent calls
([#4](https://github.com/esploro-group/regulus/issues/4)).

## What this is meant to do

Once [#4](https://github.com/esploro-group/regulus/issues/4) lands, these
~30 lines give you an ADK agent with policy guards, privacy redaction,
audit emission, kill-switch readiness, model-risk gating, and residency
pinned to the UK, each control a `BasePlugin` that the Spring
auto-configuration hands to the ADK `Runner`.

## Next

- [Your first compliant agent](first-compliant-agent.md) — add more
  profiles and see what changes.
- [Multi-agent with A2A](multi-agent-a2a.md) — agents talking to agents.
- [Deploy to Vertex AI Agent Engine](vertex-deploy.md) — production path.
