# CLAUDE.md - AI Assistant Guide for BFF-GraphQL Repository

## Repository Overview

This is a **scaffold generator repository** for creating production-ready GraphQL BFF (Backend for Frontend) servers. It's NOT the actual application code - it's a generator that creates complete GraphQL projects via the `setup.sh` script.

### Key Distinction
- **This Repo**: Contains the generator script (`setup.sh`) and documentation
- **Generated Projects**: Complete GraphQL servers with all boilerplate code

## Repository Structure

```
BFF-GraphQL/
├── README.md          # Documentation for the generated projects
├── setup.sh           # Main scaffold generator script
└── .git/              # Git repository metadata
```

**Important**: The project structure shown in README.md describes the GENERATED project, not this repository.

## What the Generator Creates

When users run `./setup.sh`, it generates a complete GraphQL BFF server with:

### Project Architecture
```
<project-name>/
├── src/
│   ├── graphql/
│   │   ├── schemas/       # GraphQL type definitions (.js files using gql tag)
│   │   ├── resolvers/     # Data fetching logic with caching
│   │   └── index.js       # Apollo Server setup with middleware
│   ├── utils/
│   │   └── cache.js       # Redis/Memory caching abstraction
│   ├── middleware/        # Validation logic (in graphql/index.js)
│   ├── config/
│   │   └── index.js       # Environment configuration loader
│   └── server.js          # Application entry point
├── tests/
│   └── graphql/           # Test files (structure only)
├── dist/                  # Production build output (esbuild)
├── logs/                  # Winston log files
│   ├── error.log          # Error-level logs
│   └── combined.log       # All logs
├── .env                   # Environment configuration
├── .gitignore             # Git ignore rules
├── esbuild.config.js      # Build configuration
└── package.json           # Dependencies and scripts
```

## Technology Stack (Generated Projects)

### Core Dependencies
- **Runtime**: Node.js v18+ with ESM modules (`"type": "module"`)
- **GraphQL**: Apollo Server 4 with Express integration
- **Caching**: Redis (optional, toggleable) via `rediss` package
- **Logging**: Winston with JSON structured logging
- **Build Tool**: esbuild for production bundling
- **Dev Server**: nodemon for hot reloading

### Key Dependencies
```json
{
  "dependencies": [
    "express",              // Web server
    "@apollo/server",       // GraphQL server
    "graphql",              // GraphQL core
    "graphql-tag",          // gql template literals
    "dotenv",               // Environment variables
    "morgan",               // HTTP request logging
    "winston",              // Structured logging
    "@graphql-tools/schema",// Schema composition
    "rediss",               // Redis client
    "encoding"              // Required by some deps
  ],
  "devDependencies": [
    "nodemon",              // Dev server
    "eslint",               // Linting (structure only)
    "prettier",             // Code formatting (structure only)
    "jest",                 // Testing (structure only)
    "supertest",            // API testing
    "esbuild"               // Production bundler
  ]
}
```

## Development Workflows

### For the Generator Repository (This Repo)

#### Modifying the Setup Script
1. **Edit** `setup.sh` to change generated project structure
2. **Test** by running the script in a temporary directory
3. **Document** changes in README.md
4. **Commit** with descriptive messages about what generator changes were made

#### Common Modifications
- **Adding new files**: Add new `cat <<EOL > filename` blocks in setup.sh
- **Changing dependencies**: Update the `pnpm add` commands in setup.sh:712-754
- **Updating templates**: Modify the heredoc content between `<<EOL` and `EOL`

### For Generated Projects (What Users Work With)

#### Development Mode
```bash
pnpm dev  # Runs nodemon src/server.js with hot reload
```
- Auto-reloads on file changes
- Uses .env for configuration
- Logs to console and files
- GraphQL Playground available at http://localhost:4000/graphql

#### Production Build
```bash
pnpm run build  # Bundles with esbuild to dist/
pnpm start      # Runs NODE_ENV=production node dist/server.js
```

#### Environment Configuration
```env
PORT=4000                          # Server port
NODE_ENV=development               # Runtime environment
ENABLE_REDIS=false                 # Toggle Redis caching
REDIS_URL=redis://localhost:6379   # Redis connection string
```

## Code Conventions and Patterns

### 1. ESM Modules Throughout
- All files use `import/export` syntax
- Package.json has `"type": "module"`
- Use `.js` extensions in imports: `import x from './file.js'`

### 2. GraphQL Schema Pattern
```javascript
// src/graphql/schemas/user.js
import { gql } from 'graphql-tag';

export default gql`
  type User {
    id: ID!
    name: String!
    email: String!
  }

  type Query {
    getUser(id: ID!): User
  }
`;
```

### 3. Resolver Pattern with Caching
```javascript
// src/graphql/resolvers/user.js
import { cache } from '../../utils/cache.js';

export default {
  Query: {
    getUser: async (_, { id }) => {
      // Try cache first
      const cached = await cache.get(`user:${id}`);
      if (cached) return cached;

      // Fetch data
      const user = await fetchUser(id);

      // Cache result
      if (user) await cache.set(`user:${id}`, user);
      return user;
    }
  }
};
```

### 4. Caching Abstraction
The cache utility gracefully handles Redis being disabled:
```javascript
// src/utils/cache.js exports:
cache.set(key, value, ttl)  // Returns early if Redis disabled
cache.get(key)              // Returns null if Redis disabled
cache.del(key)              // No-op if Redis disabled
```

### 5. Logging Pattern
```javascript
// Winston logger configured in src/graphql/index.js
logger.info('Info message');
logger.warn('Warning message');
logger.error({ message, stack, path, method });  // Structured errors
```

### 6. Error Handling
- Validation middleware checks Content-Type
- Custom error handler logs errors and returns sanitized responses
- 404 handler for unmatched routes
- All middleware errors caught and logged

## AI Assistant Guidelines

### When Working with This Repository

#### Understanding Context
1. **Always clarify**: Is the user asking about the generator repo or a generated project?
2. **Generator changes**: Modify `setup.sh` heredoc blocks
3. **Documentation changes**: Update `README.md`

#### Modifying the Generator Script

**DO:**
- Read the entire setup.sh before making changes
- Test changes by examining the heredoc syntax carefully
- Maintain consistent formatting in heredoc blocks
- Update README.md to reflect generator changes
- Preserve the script's structure and flow

**DON'T:**
- Break heredoc syntax (watch for EOF markers and quotes)
- Add features without updating dependencies in the pnpm add command
- Change the project structure without updating README.md
- Modify the script without understanding the full generation flow

#### Common Tasks

**Adding a New Schema/Resolver Pair:**
1. Add new heredoc block for schema file: `cat <<EOL > src/graphql/schemas/newtype.js`
2. Add new heredoc block for resolver file: `cat <<EOL > src/graphql/resolvers/newtype.js`
3. Update the example in README.md
4. Consider if new dependencies are needed

**Changing Build Configuration:**
1. Modify the esbuild.config.js heredoc in setup.sh
2. Update the scripts section in package.json heredoc
3. Document changes in README.md

**Adding Middleware:**
1. Create new heredoc for middleware file
2. Update src/graphql/index.js to import and use it
3. Document the middleware in README.md

### For Generated Projects (When User Has Run setup.sh)

#### Adding New GraphQL Types
1. Create new schema file in `src/graphql/schemas/`
2. Create new resolver file in `src/graphql/resolvers/`
3. Update `src/graphql/index.js` to merge types and resolvers
4. Use caching pattern for data fetching

#### Working with Redis
- Check `ENABLE_REDIS` environment variable
- All cache operations are safe to call even when disabled
- Use cache keys with namespaces: `user:${id}`, `post:${id}`
- Default TTL is 3600 seconds (1 hour)

#### Error Handling Best Practices
- Let Winston handle all logging
- Don't log to console.log directly in resolvers
- Use structured logging with context: `logger.error({ message, ...context })`
- Errors in resolvers are caught by Apollo Server automatically

#### Testing Approach
- Jest framework is installed but tests need to be written
- Use supertest for integration tests
- Test resolvers with mocked cache
- Test error handling paths

## File Modification Guidelines

### When to Modify setup.sh
- Adding new generated files
- Changing project structure
- Updating dependencies
- Modifying default configuration
- Adding new npm scripts

### When to Modify README.md
- Changing project structure
- Adding/removing features
- Updating environment variables
- Changing scripts
- Adding new documentation sections

### Shell Script Best Practices
1. **Heredoc Syntax**: Use `cat <<EOL > file` for multi-line file generation
2. **Quoting**: Use `cat <<'EOL'` to prevent variable expansion in heredoc
3. **Variable Expansion**: Use `$PROJECT_NAME` in heredoc without quotes when needed
4. **Error Handling**: Check file creation with `[ ! -f file ]`
5. **Dependencies**: Keep pnpm add commands in single lines

## Common Issues and Solutions

### Generator Script Issues

**Issue**: Heredoc syntax errors
- **Cause**: Missing or mismatched EOL markers
- **Fix**: Ensure each `cat <<EOL` has matching `EOL` on its own line

**Issue**: Generated package.json is invalid
- **Cause**: JSON syntax errors in heredoc
- **Fix**: Validate JSON structure in heredoc blocks

**Issue**: Permissions errors running setup.sh
- **Solution**: Run `chmod +x setup.sh` first

### Generated Project Issues

**Issue**: Module not found errors
- **Cause**: Missing .js extension in imports
- **Fix**: Use `import x from './file.js'` not `import x from './file'`

**Issue**: Redis connection errors
- **Solution**: Set `ENABLE_REDIS=false` in .env if Redis not available
- **Note**: Cache gracefully degrades to no-op

**Issue**: Build fails with external module errors
- **Solution**: Add problematic modules to esbuild.config.js `external` array

## Git Workflow

### Branch Strategy
- Work on feature branches: `claude/claude-md-*` for AI assistant work
- Main branch contains stable generator
- Always commit and push to designated feature branches

### Commit Message Guidelines
- **Generator changes**: "Update setup.sh: [what changed]"
- **Documentation**: "Update README.md: [what changed]"
- **Features**: "Add [feature] to generator template"
- **Fixes**: "Fix [issue] in generated [file]"

### Before Committing
1. Verify setup.sh syntax is valid
2. Test that the generator still works
3. Update README.md if structure changed
4. Check that all heredoc blocks are properly closed

## Security Considerations

### In Generated Projects
- Environment variables for secrets (never commit .env)
- Input validation in middleware
- Error messages don't leak sensitive info
- Redis connections use lazy initialization
- Proper SIGINT handling for clean shutdowns

### In Generator
- No hardcoded secrets
- .env.example provided, not .env with real values
- .gitignore includes sensitive files
- Default to Redis disabled for security

## Performance Considerations

### Generated Projects
- Redis caching reduces database/API calls
- esbuild provides fast production builds
- ESM modules for better tree-shaking
- Winston async logging doesn't block requests
- Lazy Redis connection (only connects if enabled)

### Generator Script
- pnpm for faster installs than npm
- Minimal generated project size
- Only production dependencies included

## Extension Points

### Common Extensions to Generator

1. **Database Integration**
   - Add database client to dependencies
   - Create db connection utility
   - Add migration support

2. **Authentication**
   - Add auth middleware
   - Add JWT/session support
   - Create auth resolvers

3. **Testing Suite**
   - Add example test files
   - Configure Jest properly
   - Add test data fixtures

4. **API Integration**
   - Add HTTP client (axios, node-fetch)
   - Create API client utilities
   - Add retry/circuit breaker logic

5. **Type Safety**
   - Add TypeScript support
   - Generate types from schemas
   - Add type checking scripts

## Quick Reference

### Generator Commands
```bash
chmod +x setup.sh      # Make executable
./setup.sh             # Run generator
cd <project-name>      # Enter generated project
```

### Generated Project Commands
```bash
pnpm dev              # Development with hot reload
pnpm run build        # Production build
pnpm start            # Run production build
```

### Key Files to Modify in Generator
- `setup.sh`: All generated code and structure
- `README.md`: User-facing documentation

### Key Files in Generated Projects
- `src/server.js`: Application entry point
- `src/graphql/index.js`: Apollo Server setup
- `src/config/index.js`: Configuration management
- `src/utils/cache.js`: Caching abstraction
- `.env`: Environment configuration

## Additional Notes for AI Assistants

1. **Always ask for clarification** if uncertain whether user is working with generator or generated project
2. **Read before modifying**: Always read setup.sh completely before making changes
3. **Test heredoc syntax**: Shell heredoc syntax is fragile, be careful with quotes and markers
4. **Maintain consistency**: Follow existing patterns in the generator
5. **Document everything**: Update README.md for any structural changes
6. **Think about users**: Consider developer experience of generated projects
7. **Security first**: Never add secrets or vulnerabilities to templates
8. **Keep it simple**: Don't over-engineer the generator or templates

## Version Information

- **Node.js**: v18+ required
- **pnpm**: Auto-installed if missing
- **Apollo Server**: v4
- **GraphQL**: Latest compatible version
- **esbuild**: Latest for fast builds

Last updated: 2025-11-27
