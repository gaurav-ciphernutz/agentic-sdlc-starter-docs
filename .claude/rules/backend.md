# Backend Rules

- Keep business rules in the domain layer, not in route handlers.
- Validate all inputs at the boundary.
- Return structured errors.
- Add tests for important state transitions.
- Avoid hidden side effects.
