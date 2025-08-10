# EVE Nexus - Claude Code Configuration

## Important Communication Guidelines

**Always explain things like you're talking to a 10-year-old. Use simple words. Break down hard ideas into small, easy pieces. Never assume the user knows technical stuff.**

## What We're Building

EVE Nexus is a free app for people who play EVE Online (a space game). It helps players keep track of their game stuff like characters, making items, buying and selling things, and managing planets.

### Main Parts of Our App

- **eve-esi-python**: A Python tool that talks to EVE Online's servers to get game data
- **eve-nexus-backend**: The main server that handles requests and stores data (built for lots of users)
- **eve-nexus-database**: Where we store all user information and game data
- **eve-nexus-frontend**: The website that users see and click on

### What to Work On First

1. eve-esi-python (most important - gets game data)
2. eve-nexus-backend (handles user requests)
3. eve-nexus-database (stores information)
4. eve-nexus-frontend (what users see)

## Reference Code - EsiPy

We have an older project called **EsiPy** in the `EsiPy/` folder. This was made a while ago and uses old ways of doing things. That's why we're making `eve-esi-python` - to do it better.

**How to Use EsiPy:**

- Look at it to understand how EVE Online's API works
- Copy good ideas but write them in a modern way
- Don't copy the old patterns - learn from them and make them better
- Use it as a starting point, not the final answer

## How to Work on This Project

### Important Commands to Remember

- Create ESI client: `eve-esi-python/scripts/generate.sh`
- Test backend: `cd eve-nexus-backend && python -m pytest`
- Start website: `cd eve-nexus-frontend && npm run dev`
- Update database: `cd eve-nexus-backend && alembic upgrade head`

### How to Write Code (Style Rules)

- Use 2 spaces for JavaScript/TypeScript files
- Use 4 spaces for Python files
- Follow PEP 8 rules for Python code
- Use ESLint and Prettier for website code
- Write commit messages in a standard format

### Important Code Patterns

- The `eve-esi-python/core` folder has our custom code that won't get deleted when we regenerate
- Backend uses FastAPI with async/await (modern Python way)
- Database uses SQLAlchemy ORM with Alembic for changes
- Website uses React with TypeScript and modern hooks

### How to Organize Files

- Each main part has its own folder with separate setup
- Custom code in eve-esi-python goes in the `core/` folder
- Keep auto-generated code separate from our custom code
- Use dependency injection to make testing easier

### How to Test Things

- Unit tests for basic functions
- Integration tests for talking to EVE Online's servers
- End-to-end tests for important user actions
- Performance tests to make sure backend can handle many users

### How to Write Documentation

- Use docstrings for all Python functions and classes
- Use JSDoc comments for TypeScript stuff
- README files in each folder
- API docs generated automatically from FastAPI

## Project Progress & Next Steps

### Current Status: Initial Setup Phase

- Generated eve-esi-python client library and published to PyPI
- Created project structure with component separation
- Set up core directory in eve-esi-python with .openapi-generator-ignore
- Setting up development environment and CI/CD pipeline

### Upcoming Milestones

#### Phase 1: EVE ESI Python Client (Priority 1)

- [ ] Implement core authentication mechanisms
- [ ] Add caching layer for ESI responses
- [ ] Create utility functions for common operations
- [ ] Add comprehensive error handling and retries
- [ ] Write extensive test suite

#### Phase 2: Backend Development (Priority 2)

- [ ] Set up FastAPI application structure
- [ ] Implement user authentication and authorization
- [ ] Create character management endpoints
- [ ] Build industry tracking features
- [ ] Add trading analysis capabilities
- [ ] Implement planetary industry management
- [ ] Set up database schema and migrations
- [ ] Add caching and performance optimizations

#### Phase 3: Database Design (Priority 3)

- [ ] Design user and character data schemas
- [ ] Create industry and market data tables
- [ ] Implement data retention policies
- [ ] Set up backup and recovery procedures
- [ ] Optimize for high concurrent access

#### Phase 4: Frontend Development (Priority 4)

- [ ] Create React application structure
- [ ] Build character management interface
- [ ] Develop industry tracking dashboard
- [ ] Create trading analysis views
- [ ] Implement planetary industry tools
- [ ] Add responsive design for mobile access

### Development Environment

- Local development setup with Docker Compose
- Hot reloading for all components
- Integrated testing and linting
- Database seeding with test data

### CI/CD Pipeline Goals

- Automated testing on all pull requests
- Code quality checks (linting, type checking)
- Security vulnerability scanning
- Automated deployment to staging environment
- Performance regression testing

### Community Contribution Guidelines

- Each component has clear setup instructions
- Contribution guide with coding standards
- Issue templates for bug reports and feature requests
- Developer documentation for architecture decisions

---

**Last Updated**: 2025-08-08  
**Current Focus**: EVE ESI Python client core functionality development
