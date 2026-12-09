# Exercise 1.1: Java Tooling, Maven, Packages, Access Modifiers & Primitives

## Goal
Build a pure-Java Maven project (`com.mastery:java-tooling-basics:1.0.0-SNAPSHOT`) that proves you understand:
1. How Maven `pom.xml` configures compilation and bytecode targets.
2. How Java packages mirror filesystem directories.
3. How **package-private** access encapsulates internal collaborators.
4. Why primitives (`long`, `int`) vs wrapper objects (`Integer`) and floating-point types (`double`) behave differently in production billing code.

---

## Prerequisites
Before compiling or running this exercise, ensure **JDK 25** and **Apache Maven** are installed and verified via:
- `java -version` (must report Java 25, **not** legacy JRE 1.8)
- `javac -version` (must report `javac 25...`)
- `mvn -version` (must report Apache Maven and Java version 25)

---

## Required Project Structure
Create the following files inside `exercises/01-java-tooling-and-basics/`:

```text
exercises/01-java-tooling-and-basics/
├── pom.xml
└── src/
    └── main/
        └── java/
            └── com/
                └── mastery/
                    └── billing/
                        ├── internal/
                        │   ├── TaxPolicy.java
                        │   └── InvoiceCalculator.java
                        └── app/
                            └── BillingApp.java
```

### 1. `pom.xml`
- Coordinates (GAV):
  - `<groupId>com.mastery</groupId>`
  - `<artifactId>java-tooling-basics</artifactId>`
  - `<version>1.0.0-SNAPSHOT</version>`
- `<properties>`:
  - `<maven.compiler.release>25</maven.compiler.release>`
  - `<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>`
  - **Why `<maven.compiler.release>` instead of `<source>`/`<target>`?** Passing `--release 25` tells `javac` to restrict both the bytecode format *and* the standard library APIs to JDK 25, preventing accidental use of newer/different JDK APIs if a machine has multiple JDKs.

### 2. `src/main/java/com/mastery/billing/internal/TaxPolicy.java`
- Declare the class as **package-private** (omit `public`: `class TaxPolicy`).
- Add a **package-private** method (e.g., `long calculateTaxCents(long taxableCents, int taxRatePercent)`) that calculates tax in `long` cents using exact integer arithmetic (e.g., rounding half-up with `(taxableCents * taxRatePercent + 50) / 100` instead of `double`).

### 3. `src/main/java/com/mastery/billing/internal/InvoiceCalculator.java`
- Declare the class as **`public`** (`public class InvoiceCalculator`) in the **same package** (`com.mastery.billing.internal`) so it can collaborate with `TaxPolicy`.
- Expose `public` methods to calculate an invoice breakdown (subtotal, discount, tax, and final total in `long` cents).
- Accept an optional discount as a nullable wrapper **`Integer discountPercent`** (e.g., `calculateTotalCents(long subtotalCents, Integer discountPercent, int taxRatePercent)`).
- Safely guard against `null` (e.g., `int effectiveDiscount = (discountPercent != null) ? discountPercent : 0;`) so auto-unboxing a `null` `Integer` never throws a `NullPointerException`.
- Validate negative inputs or out-of-range percentages if appropriate, and delegate tax calculation to `TaxPolicy`.

### 4. `src/main/java/com/mastery/billing/app/BillingApp.java`
- Declare the class as **`public`** with `public static void main(String[] args)`.
- Inside `main`:
  1. Instantiate `InvoiceCalculator` and print two invoice breakdowns:
     - One with a non-null `Integer` discount (for example, `15`).
     - One with a `null` discount (proving your `null` guard works without unboxing `NullPointerException`).
  2. Include a **commented-out** line trying to reference `TaxPolicy` directly from `BillingApp` (different package!). Briefly uncomment it, run `mvn compile` to observe the compile-time visibility error, then comment it back out.
  3. Print a side-by-side demonstration of the `double` floating-point money trap (`0.1 + 0.2`) versus exact `long` cents arithmetic (`10L + 20L`).
  4. Print a demonstration of the `Integer` cache `==` pitfall:
     - `Integer.valueOf(127) == Integer.valueOf(127)` (`true` — cached!)
     - `Integer.valueOf(128) == Integer.valueOf(128)` (`false` — two distinct heap objects!)
     - `Integer.valueOf(128).equals(Integer.valueOf(128))` (`true` — safe value equality).

---

## How to Build & Run (And Why Each Command Works)
Run these from `d:\JavaSpringMastery\exercises\01-java-tooling-and-basics`:

1. **Compile with Maven:**
   ```powershell
   mvn compile
   ```
   - **What it does:** Reads `pom.xml`, validates your directory layout (`src/main/java`), invokes `javac --release 25`, and outputs compiled `.class` bytecode files into `target/classes/`.

2. **Run the compiled bytecode on the JVM:**
   ```powershell
   java -cp target/classes com.mastery.billing.app.BillingApp
   ```
   - **What it does:** Launches the JVM, tells it via `-cp` (classpath) where the root of your compiled package tree lives (`target/classes`), and executes `main` on the **fully qualified class name** (`com.mastery.billing.app.BillingApp`), *not* a `.java` file path.

---

## Acceptance Criteria & Review Checklist
When you're done, let me know and we will review:
- [ ] `pom.xml` uses `maven.compiler.release` set to `25` and `UTF-8` encoding.
- [ ] `TaxPolicy` is package-private and inaccessible from `com.mastery.billing.app` (verified via `mvn compile` error when uncommented).
- [ ] `InvoiceCalculator` handles `null` `Integer discountPercent` safely without throwing `NullPointerException`.
- [ ] Monetary values are computed in `long` cents (no `double` in invoice math).
- [ ] `BillingApp` compiles cleanly with `mvn compile` and runs via `java -cp target/classes com.mastery.billing.app.BillingApp`, printing all 4 outputs clearly.

After review, we will generate `notes/01-java-tooling-and-basics.md` (with Mermaid diagram + Senior Interview Grinder), run your verbal interview quiz, and check off **1.1** in `ROADMAP.md`.
