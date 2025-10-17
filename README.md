# Schema Grounding for AI Agents

Production-proven framework for teaching AI agents to understand domain-specific knowledge.

## Overview

Schema Grounding enables AI agents to map natural language queries to technical operations by providing structured domain knowledge. This repository contains templates and examples for implementing schema grounding in various domains.

## Test Automation Schema Example
```yaml
events:
  - name: test_failed
    description: "Test execution resulted in failure"
    business_meaning: "Something broke and needs investigation"
    use_when: ["test failures", "broken tests", "bugs"]
    
  - name: deployment_started
    description: "New code deployed to test environment"
    business_meaning: "System state changed, potential cause of new issues"
    use_when: ["when did this break", "recent changes"]
    
  - name: timeout_exception
    description: "Selenium wait condition not met within timeout period"
    business_meaning: "Element didn't appear or action took too long"
    use_when: ["slow tests", "timing issues", "wait problems"]
    
  - name: element_not_found
    description: "Selenium locator could not find target element"
    business_meaning: "UI changed or locator is incorrect"
    use_when: ["locator failures", "UI changes", "element issues"]

reasoning_rules:
  - query_pattern: "test failures"
    check_order:
      1: deployment_started  # Check if recent code changes
      2: environment_health   # Check if test env is stable
      3: test_failed          # Analyze actual failure patterns
      
  - query_pattern: "flaky tests"
    check_order:
      1: test_retry_patterns  # Identify intermittent failures
      2: timing_correlation   # Check time-of-day patterns
      3: environment_load     # Check if CI resources constrained
```

## Quick Start

Coming soon: Complete implementation guide and working code examples.

## Framework Components

1. **Event Catalog**: Map domain events to business meaning
2. **Reasoning Rules**: Encode expert decision-making logic
3. **Domain Context**: Provide timing, patterns, and known issues

## Use Cases

- Test automation failure analysis
- CI/CD pipeline debugging
- DevOps incident response
- Manufacturing quality control
- Supply chain monitoring

## License

Apache 2.0

## Contact

[Anuj Konkati/anujkonkati26@gmail.com for questions]
```


