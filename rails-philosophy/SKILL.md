---
name: rails-philosophy
description: Apply 37signals Rails philosophy and patterns. Use when starting new features, choosing dependencies, deciding on architecture, or discussing Rails best practices. Covers vanilla Rails, avoiding over-engineering, rich models over services, CRUD everything, and what gems to avoid.
---

# Rails Philosophy - The 37signals Way

Use this skill when making architectural decisions or discussing Rails patterns in applications following 37signals conventions.

## Reference Documentation

For complete patterns and examples, see:
[REFERENCE.md](REFERENCE.md)

## Quick Reference

### Core Principle: "Vanilla Rails is Plenty"
Maximize what Rails gives you out of the box. Minimize dependencies. Resist abstractions until absolutely necessary.

### What to Avoid
- **No Devise** - Auth is ~150 lines of custom code
- **No Pundit/CanCanCan** - Authorization lives in models (`user.can_administer_card?`)
- **No dry-rb gems** - Over-engineered for most Rails apps
- **No service objects** - Business logic belongs in models
- **No Redis** - Database-backed everything (Solid Queue, Solid Cache)
- **No RSpec** - Minitest is simpler and faster

### Key Patterns
1. **Rich domain models** over service objects
2. **CRUD controllers** over custom actions
3. **Concerns** for horizontal code sharing
4. **Records as state** over boolean columns
5. **Build it yourself** before reaching for gems
