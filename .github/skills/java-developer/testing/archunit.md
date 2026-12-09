# Architecture Testing with ArchUnit

Enforce architectural boundaries, module isolation, naming conventions, API/persistence guardrails, and legacy debt baselines automatically in JUnit 5 via bytecode inspection.

---

## 1. Setup & Fast Execution

ArchUnit inspects compiled `.class` bytecode directly without booting a Spring `ApplicationContext`.

### Dependencies (Maven & Gradle)

```xml
<!-- Maven (pom.xml) -->
<dependency>
    <groupId>com.tngtech.archunit</groupId>
    <artifactId>archunit-junit5</artifactId>
    <version>1.3.0</version>
    <scope>test</scope>
</dependency>
```

```kotlin
// Gradle (build.gradle.kts)
testImplementation("com.tngtech.archunit:archunit-junit5:1.3.0")
```

### Test Class Skeleton

Always exclude test classes from production rules via `ImportOption.DoNotIncludeTests`, and declare rules as `static final ArchRule` fields so ArchUnit imports and caches bytecode once per class:

```java
import com.tngtech.archunit.core.importer.ImportOption;
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchRule;

@AnalyzeClasses(
    packages = "com.example.app",
    importOptions = {ImportOption.DoNotIncludeTests.class}
)
class ArchitectureTest {
    // @ArchTest static final ArchRule ...
}
```

> **Empty Package Gotcha**: By default, ArchUnit fails if a rule's `that()` clause matches zero classes (`failOnEmptyShould = true`). During early scaffolding, add `.allowEmptyShould(true)` to rules for layers that do not yet exist.

---

## 2. Layered & Hexagonal Boundaries

### Layered Architecture

Enforce strict top-down dependency flow (`Controller -> Service -> Repository`). Prefer `consideringAllDependencies()` over `consideringOnlyDependenciesInLayers()` so dependencies on classes outside the declared layers are also audited:

```java
import com.tngtech.archunit.library.Architectures;

@ArchTest
static final ArchRule layered_architecture_is_respected =
    Architectures.layeredArchitecture()
        .consideringAllDependencies()
        .layer("Controller").definedBy("..controller..", "..web..")
        .layer("Service").definedBy("..service..")
        .layer("Repository").definedBy("..repository..", "..persistence..")
        .layer("Domain").definedBy("..domain..", "..model..")
        .layer("Config").definedBy("..config..")
        .whereLayer("Controller").mayNotBeAccessedByAnyLayer()
        .whereLayer("Service").mayOnlyBeAccessedByLayers("Controller", "Service", "Config")
        .whereLayer("Repository").mayOnlyBeAccessedByLayers("Service", "Config")
        .whereLayer("Domain").mayOnlyBeAccessedByLayers("Controller", "Service", "Repository", "Config")
        .ignoreDependency(resideInAPackage("..app.."), resideInAnyPackage("java..", "org.springframework.."));
```

### Hexagonal / Onion Architecture

For domain-centric services, enforce inward-only dependencies where domain models and domain services never depend on web or persistence adapters:

```java
@ArchTest
static final ArchRule hexagonal_architecture_is_respected =
    Architectures.onionArchitecture()
        .domainModels("..domain.model..")
        .domainServices("..domain.service..")
        .applicationServices("..application..")
        .adapter("web", "..adapter.in.web..")
        .adapter("persistence", "..adapter.out.persistence..")
        .adapter("messaging", "..adapter.out.messaging..")
        .withOptionalLayers(true);
```

---

## 3. Modular Monolith & Slice Isolation

In package-by-feature / modular monolith layouts (`com.example.app.<module>..`), keep bounded contexts decoupled and free of cyclic dependencies.

### Cycle Detection & Cross-Slice Isolation

```java
import com.tngtech.archunit.library.dependencies.SlicesRuleDefinition;

@ArchTest
static final ArchRule modules_should_be_free_of_cycles =
    SlicesRuleDefinition.slices()
        .matching("com.example.app.(*)..")
        .should().beFreeOfCycles();

@ArchTest
static final ArchRule modules_should_not_depend_on_each_other =
    SlicesRuleDefinition.slices()
        .matching("com.example.app.(*)..")
        .should().notDependOnEachOther()
        .ignoreDependency(
            resideInAPackage("com.example.app.."),
            resideInAnyPackage("com.example.app.shared..", "com.example.app.common..")
        );
```

### Public API vs `internal` Package Encapsulation

When modules expose a public API (e.g., DTOs, events, service interfaces) and hide implementation details in `..internal..`:

```java
import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;

@ArchTest
static final ArchRule internal_packages_should_not_be_accessed_from_outside =
    noClasses()
        .that().resideOutsideOfPackage("..order..")
        .should().dependOnClassesThat().resideInAPackage("..order.internal..");
```

*(Note: If using Spring Modulith, `ApplicationModules.of(App.class).verify()` complements ArchUnit with Spring-aware module metadata.)*

---

## 4. Naming & Annotation Conventions

Keep package placement, class suffixes, and stereotypes consistent across the codebase:

```java
import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.classes;
import org.springframework.stereotype.Controller;
import org.springframework.stereotype.Repository;
import org.springframework.stereotype.Service;
import org.springframework.web.bind.annotation.RestController;

@ArchTest
static final ArchRule controllers_naming_and_location =
    classes()
        .that().areAnnotatedWith(RestController.class)
        .or().areAnnotatedWith(Controller.class)
        .should().resideInAnyPackage("..controller..", "..web..")
        .andShould().haveSimpleNameEndingWith("Controller");

@ArchTest
static final ArchRule services_naming_and_annotation =
    classes()
        .that().resideInAPackage("..service..")
        .and().areTopLevelClasses()
        .and().areNotInterfaces()
        .should().beAnnotatedWith(Service.class)
        .andShould().haveSimpleNameEndingWith("Service");

@ArchTest
static final ArchRule repositories_naming_and_location =
    classes()
        .that().areAnnotatedWith(Repository.class)
        .or().areAssignableTo(org.springframework.data.repository.Repository.class)
        .should().resideInAnyPackage("..repository..", "..persistence..")
        .andShould().haveSimpleNameEndingWith("Repository");
```

---

## 5. API & Persistence Guardrails

### Prevent Controllers from Exposing JPA `@Entity` Types

Checking only the raw return type misses generic wrappers like `ResponseEntity<OrderEntity>` or `Page<OrderEntity>`. Inspect `getAllInvolvedRawTypes()` on every endpoint method (both return types and parameter types):

```java
import com.tngtech.archunit.core.domain.JavaClass;
import com.tngtech.archunit.core.domain.JavaMethod;
import com.tngtech.archunit.lang.ArchCondition;
import com.tngtech.archunit.lang.ConditionEvents;
import com.tngtech.archunit.lang.SimpleConditionEvent;
import jakarta.persistence.Entity;
import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.methods;

@ArchTest
static final ArchRule controllers_should_not_expose_jpa_entities =
    methods()
        .that().areDeclaredInClassesThat().resideInAnyPackage("..controller..", "..web..")
        .and().arePublic()
        .should(notInvolveJpaEntities());

private static ArchCondition<JavaMethod> notInvolveJpaEntities() {
    return new ArchCondition<>("not accept or return @Entity types") {
        @Override
        public void check(JavaMethod method, ConditionEvents events) {
            for (JavaClass involvedType : method.getAllInvolvedRawTypes()) {
                if (involvedType.isAnnotatedWith(Entity.class)) {
                    String msg = String.format(
                        "Controller method %s exposes JPA @Entity %s",
                        method.getFullName(), involvedType.getSimpleName()
                    );
                    events.add(SimpleConditionEvent.violated(method, msg));
                }
            }
        }
    };
}
```

### Ban Field Injection & Enforce Constructor Injection

```java
import com.tngtech.archunit.library.GeneralCodingRules;
import org.springframework.beans.factory.annotation.Autowired;
import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noFields;

@ArchTest
static final ArchRule no_field_injection =
    GeneralCodingRules.NO_CLASSES_SHOULD_USE_FIELD_INJECTION;

@ArchTest
static final ArchRule no_autowired_fields =
    noFields().should().beAnnotatedWith(Autowired.class)
        .because("Use constructor injection for mandatory dependencies and testability");
```

### Block Forbidden & Legacy APIs

Combine ArchUnit's built-in `GeneralCodingRules` with project-specific bans (e.g., blocking `RestTemplate` in favor of `RestClient`, or `java.util.Date` in favor of `java.time`):

```java
import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;

@ArchTest
static final ArchRule no_standard_streams =
    GeneralCodingRules.NO_CLASSES_SHOULD_ACCESS_STANDARD_STREAMS;

@ArchTest
static final ArchRule no_generic_exceptions =
    GeneralCodingRules.NO_CLASSES_SHOULD_THROW_GENERIC_EXCEPTIONS;

@ArchTest
static final ArchRule no_legacy_date_or_rest_template =
    noClasses()
        .should().dependOnClassesThat().belongToAnyOf(
            java.util.Date.class,
            java.util.Calendar.class,
            org.springframework.web.client.RestTemplate.class
        )
        .because("Use java.time.* and Spring RestClient instead");

@ArchTest
static final ArchRule controllers_should_not_be_transactional =
    noClasses()
        .that().resideInAnyPackage("..controller..", "..web..")
        .should().beAnnotatedWith(org.springframework.transaction.annotation.Transactional.class)
        .because("Transaction boundaries belong in the service layer");
```

---

## 6. Legacy Debt Baselines (Freezing)

When introducing ArchUnit to an established codebase with existing violations, wrap rules with `FreezingArchRule.freeze(...)`. Existing violations are recorded in a baseline store so builds pass today while **any new violation fails the build immediately**.

```java
import com.tngtech.archunit.library.freeze.FreezingArchRule;

@ArchTest
static final ArchRule no_new_field_injection =
    FreezingArchRule.freeze(GeneralCodingRules.NO_CLASSES_SHOULD_USE_FIELD_INJECTION);

@ArchTest
static final ArchRule no_new_layer_violations =
    FreezingArchRule.freeze(layered_architecture_is_respected);
```

### Configuring `src/test/resources/archunit.properties`

Configure the violation store so baselines are committed to Git and CI never silently creates or expands the debt store:

```properties
# Store baseline violations under version control
freeze.store.default.path=src/test/resources/archunit_store

# Set to true locally ONLY when initializing or intentionally updating the baseline; keep false in CI
freeze.store.default.allowStoreCreation=false
freeze.store.default.allowStoreUpdate=false
```

### Workflow for Burning Down Legacy Debt
1. **Initialize once**: Run tests locally with `-Darchunit.freeze.store.default.allowStoreCreation=true -Darchunit.freeze.store.default.allowStoreUpdate=true` and commit `src/test/resources/archunit_store/` to Git.
2. **Protect CI**: Keep `allowStoreCreation=false` and `allowStoreUpdate=false` in `archunit.properties`. Any newly introduced violation fails CI.
3. **Ratchet down**: When refactoring removes old violations, `FreezingArchRule` automatically shrinks the stored violations if `allowStoreUpdate=true` (or re-run locally with `-Darchunit.freeze.store.default.allowStoreUpdate=true` and commit the smaller store). Once empty, unwrap `FreezingArchRule.freeze(...)`.
