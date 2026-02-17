## Git Workflow

### Branch Naming Convention
- `feature/feature-name` - New features
- `bugfix/bug-description` - Bug fixes
- `hotfix/critical-fix` - Urgent fixes

### Commit Message Format
\`\`\`
type(scope): brief description

- feat: New feature
- fix: Bug fix
- docs: Documentation
- refactor: Code refactoring
\`\`\`

## Code Review Process
1. Create feature branch
2. Make changes and commit
3. Open pull request
4. At least one team member reviews
5. Address feedback
6. Merge after approval

## Frontend Standards
- Use functional components
- Follow React hooks best practices
- Consistent naming: PascalCase for components
- Props validation

## Backend Standards
- Follow layered architecture (Controller -> Service -> Repository)
- Use DTOs for all API endpoints
- Implement proper exception handling
- Add @PreAuthorize for secured endpoints
