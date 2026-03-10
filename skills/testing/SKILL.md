# Testing Skill

Write effective tests and debug failures.

## Test Pyramid

```
       /\
      /  \     E2E Tests (few)
     /----\    
    /      \   Integration Tests
   /--------\  
  /          \ Unit Tests (many)
```

## Unit Testing Principles

1. **Arrange-Act-Assert** pattern
2. Test one thing per test
3. Use descriptive names
4. Keep tests independent

## Mocking Rules

- Mock external dependencies (APIs, databases)
- Don't mock internals
- Use real objects when practical

## Debugging Failures

1. Read the error message carefully
2. Check the test setup
3. Verify assertions
4. Look for flaky tests

## Coverage

- Aim for 80% coverage
- Focus on critical paths
- Test edge cases
