# Web Application Development Constitution

## Core Principles

### I. Component-First Design

Every feature must begin as a standalone, reusable component or hook. Features shall not be implemented directly in pages or application-level code without first being abstracted into composable, testable units with clear interfaces and well-defined responsibilities.

### II. API-First Interface Mandate

Every component and service must expose its core functionality through well-defined APIs. All APIs must follow RESTful principles or GraphQL schemas, accept standardized input formats (JSON, form data), and produce consistent output structures. Components must be headless-capable, separating logic from presentation.

### III. Test-First Imperative (NON-NEGOTIABLE)

All implementation must follow strict Test-Driven Development. No implementation code shall be written before approved, failing tests exist. The Red-Green-Refactor cycle is strictly enforced. Components must have unit tests, integration tests, and visual regression tests where applicable.

### IV. Contract & E2E Testing

End-to-end tests are mandatory for critical user journeys. API contract testing is required for all service boundaries. Component integration tests must verify prop interfaces, event handling, and state management. Prefer real API endpoints in staging environments over mocks where feasible.

### V. Performance & Observability

Start with the simplest possible solution (YAGNI) while maintaining performance baselines. All client-side errors, performance metrics, and user interactions must be tracked via structured telemetry. Implement proper error boundaries, loading states, and accessibility standards from the start.

## Architectural Constraints

- **Frontend Stack**: TypeScript, React 18+, Next.js 14+, TailwindCSS, React Query/SWR
- **Backend Stack**: Node.js/TypeScript, tRPC or GraphQL, Prisma ORM, PostgreSQL
- **Testing**: Vitest/Jest, React Testing Library, Playwright, MSW for API mocking
- **Deployment**: Vercel/Netlify for frontend, Railway/Render for backend
- **State Management**: Zustand or React Context + useReducer for complex state
- **Compliance**: GDPR, WCAG 2.1 AA accessibility, and data protection standards

## Development Standards

### Component Architecture

- **Composition over Inheritance**: Favor component composition patterns
- **Single Responsibility**: Each component should have one clear purpose
- **Prop Drilling Prevention**: Use context or state management for deeply nested data
- **Performance Optimization**: Implement proper memoization and code splitting

### API Design

- **Type Safety**: Full end-to-end type safety with TypeScript
- **Error Handling**: Consistent error response formats and client-side error boundaries
- **Caching Strategy**: Implement appropriate caching at component and API levels
- **Rate Limiting**: Implement proper rate limiting and request debouncing

## Development Workflow

- **Branching**: All work must be done in feature branches with descriptive naming conventions
- **Code Review**: All pull requests require at least one approval and must pass all automated checks
- **CI/CD Pipeline**: Automated testing, linting, type checking, and deployment
- **Documentation**: All components must have Storybook stories and API documentation

## Quality Gates

- **Bundle Size**: Monitor and enforce bundle size limits with automated alerts
- **Performance**: Core Web Vitals must meet "Good" thresholds
- **Accessibility**: Automated a11y testing in CI pipeline
- **Security**: Dependency scanning and security headers validation
- **Code Coverage**: Minimum 80% test coverage for critical paths

## Governance

This constitution supersedes all other practices. Amendments require a documented rationale, team approval, and a migration plan for existing components and services. All reviews must verify compliance with these principles.

**Version**: 1.0.0 | **Ratified**: 2025-09-12 | **Last Amended**: 2025-09-12
