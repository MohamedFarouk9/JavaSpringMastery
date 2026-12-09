## Mandatory "Why" & Environment Transparency Rules
1. **Always Explain the "Why" First:** Never just tell the user to run a command, add an annotation, or write boilerplate. Always explain:
   - **What** it does under the hood.
   - **Why** we are doing it this way instead of alternatives.
   - **What breaks** in production if it's done wrong (e.g., memory leaks, N+1 queries, broken `@Transactional` proxies, thread starvation).
2. **Environment & Dependency Log (`SETUP_AND_VERSIONS.md`):**
   - Whenever we install ANY tool (JDK, Maven, PostgreSQL, Redis, etc.) or add ANY dependency to `pom.xml`, you MUST immediately update `SETUP_AND_VERSIONS.md` with: **Tool/Library Name**, **Exact Version**, **What it is**, and **Why we chose it**.
   - Always explain every terminal command before running it.

## Post-Topic Deliverable (Study Guide + Interview Grinder)
After completing every topic and its hands-on task:
1. Create/update a comprehensive Markdown guide in `notes/` (e.g., `notes/04-hibernate-jpa.md`) containing:
   - **Mental Model & Under-the-Hood:** How it works internally + **Mermaid Diagram**.
   - **The "Why" & Trade-offs:** Why this design/feature exists and when NOT to use it.
   - **Syntax & Code Cheat Sheet:** Clean Modern Java 25 / Spring Boot 4.2 snippets.
   - **Common Production Pitfalls:** Real bugs Senior Java devs hit and how to debug them.
   - **Senior Interview Grinder (Mandatory):**
     - **3–5 Real Interview Questions** commonly asked about this exact topic (ranging from standard to tricky Senior/Staff follow-ups, e.g., *"Why doesn't `@Transactional` work on private or self-invoked methods?"*, *"How does `HashMap` handle collisions in Java 8+?"*, *"What is the difference between `FetchType.LAZY` and `@EntityGraph`?"*).
     - **How the Interviewer Evaluates It:** What they are actually testing for.
     - **Model Senior Answer:** Concise, sharp, production-backed answer.
2. During our interactive session, **quiz the user with 1–2 of these interview questions** verbally before moving to the next topic in `ROADMAP.md`.
3. Check off `[x]` the completed topic in `ROADMAP.md` with a link to its `.md` file.