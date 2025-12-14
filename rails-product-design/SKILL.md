---
name: rails-product-design
description: Understand product design patterns that emerge from 37signals technical decisions. Use when discussing feature design, UX decisions, or how technical choices influence product behavior. Covers entropy systems, state-as-records for rich UI, and simplicity-first approaches.
---

# Rails Product Design - 37signals Patterns

Use this skill when discussing product design decisions in applications following 37signals conventions.

## Reference Documentation

For complete patterns and examples, see:
[REFERENCE.md](REFERENCE.md)

## Quick Reference

### Technical Decisions Drive Product Features

| Technical Choice | Product Benefit |
|------------------|-----------------|
| State as records | Rich activity history, audit trail |
| Entropy/auto-postpone | Self-cleaning todo lists |
| URL-based tenancy | Shareable deep links |
| Magic link auth | Frictionless login |
| Binary golden state | Simple prioritization |
| Database queues | Reliable, transactional |

### Entropy System (Auto-Postpone)
Cards automatically get "postponed" after inactivity. Keeps todo lists from becoming graveyards.

```ruby
class Card::Entropic
  class_methods do
    def auto_postpone_all_due
      due_to_be_postponed.find_each do |card|
        card.auto_postpone(user: card.account.system_user)
      end
    end
  end
end
```

### State Records Enable Rich UI
Because states are records (not booleans), the UI can show when, who, and filter by actor:

```erb
<%= "Closed #{time_ago_in_words(card.closed_at)} by #{card.closed_by.name}" %>
```

### Golden Cards (Not Priority Numbers)
Binary "golden" state is simpler than priority numbers. Forces decisions: is this important or not? No priority 1 vs 2 vs 3 debates.
