---
name: rails-models
description: Design Rails models following 37signals patterns. Use when creating models, concerns, associations, implementing state management (state-as-records not booleans), POROs, scopes, callbacks, or validations. Covers rich domain models over service objects.
---

# Rails Models - 37signals Patterns

Use this skill when designing or modifying Rails models in applications following 37signals conventions.

## Reference Documentation

For complete patterns and examples, see:
[REFERENCE.md](REFERENCE.md)

## Quick Reference

### State as Records (Not Booleans)
Instead of `closed: boolean`, use a separate record with timestamps and who did it:

```ruby
# BAD: Boolean column
scope :closed, -> { where(closed: true) }

# GOOD: Separate record
has_one :closure, dependent: :destroy
scope :closed, -> { joins(:closure) }
scope :open, -> { where.missing(:closure) }

def closed?
  closure.present?
end
```

### Concerns for Horizontal Behavior
Each concern is self-contained with associations, scopes, and methods:

```ruby
module Card::Closeable
  extend ActiveSupport::Concern

  included do
    has_one :closure, dependent: :destroy
    scope :closed, -> { joins(:closure) }
  end

  def close(user: Current.user)
    create_closure!(user: user) unless closed?
  end
end
```

### Naming Conventions
- **Verb methods** for actions: `card.close`, `card.reopen`, `board.publish`
- **Predicate methods** for state: `card.closed?`, `card.golden?`
- **Concerns as adjectives**: `Closeable`, `Publishable`, `Watchable`
