# Rails 37signals Skills for Claude Code

A collection of Claude Code skills that encode 37signals/Basecamp Rails patterns and conventions, extracted from analyzing the [Fizzy](https://github.com/basecamp/fizzy) codebase.

## Installation

Copy the skill folders you want into your project's `.claude/skills/` directory:

```bash
# Copy all skills
cp -r rails-* /path/to/your/project/.claude/skills/

# Or copy specific skills
cp -r rails-models /path/to/your/project/.claude/skills/
cp -r rails-testing /path/to/your/project/.claude/skills/
```

Or install globally for all projects:

```bash
cp -r rails-* ~/.claude/skills/
```

## Available Skills

| Skill | Description |
|-------|-------------|
| `rails-philosophy` | Core 37signals Rails patterns: vanilla Rails, rich models over services, what gems to avoid |
| `rails-models` | Model concerns, state-as-records (not booleans), POROs, scopes, callbacks |
| `rails-routing-controllers` | CRUD-centric routing, thin controllers, controller concerns |
| `rails-auth-security` | Passwordless magic link auth, authorization in models, CSP, CSRF |
| `rails-turbo-hotwire` | Turbo Frames/Streams, morphing, view helpers wrapping Stimulus |
| `rails-stimulus` | Stimulus controller patterns, reusable controller catalog |
| `rails-css-architecture` | Modern CSS: layers, OKLCH colors, design tokens, no preprocessors |
| `rails-testing` | Minitest (not RSpec), fixtures (not factories), test evolution patterns |
| `rails-background-jobs` | Solid Queue (no Redis), `_later`/`_now` convention, event-driven activity |
| `rails-caching` | HTTP caching with ETags, fragment caching, `touch: true` invalidation |
| `rails-database-multitenancy` | URL-based multi-tenancy, account scoping, multiple databases |
| `rails-pwa` | Minimal service worker, push notifications, app badges |
| `rails-product-design` | How technical decisions drive product features |

## How Skills Work

Each skill folder contains:
- `SKILL.md` - Frontmatter with name/description + quick reference
- `REFERENCE.md` - Comprehensive patterns and code examples

Claude automatically activates relevant skills based on your request. For example, asking "help me design a model for tracking card status" will trigger `rails-models`.

## Key Patterns

### Rich Models Over Service Objects
```ruby
# Business logic in models, not services
card.close(user: Current.user)
card.closed?
```

### State as Records (Not Booleans)
```ruby
has_one :closure, dependent: :destroy
scope :closed, -> { joins(:closure) }
scope :open, -> { where.missing(:closure) }
```

### CRUD Everything
```ruby
# New resources for state changes
resource :closure      # POST to close, DELETE to reopen
resource :goldness     # POST to gild, DELETE to ungild
```

### No Redis, Database Everything
- Solid Queue for jobs
- Solid Cache for caching
- Solid Cable for WebSockets

## Source

Patterns extracted from [Fizzy](https://github.com/basecamp/fizzy) - 37signals' open-source project management tool.

## License

MIT
