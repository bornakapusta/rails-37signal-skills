---
name: rails-background-jobs
description: Implement background jobs following 37signals patterns. Use when creating jobs, setting up Solid Queue, implementing recurring tasks, event tracking, activity systems, webhooks, or mailers. No Redis, database-backed everything.
---

# Rails Background Jobs - 37signals Patterns

Use this skill when implementing background jobs in applications following 37signals conventions.

## Reference Documentation

For complete patterns and examples, see:
[REFERENCE.md](REFERENCE.md)

## Quick Reference

### Shallow Jobs, Rich Models
Jobs just call model methods:

```ruby
class NotifyRecipientsJob < ApplicationJob
  def perform(notifiable)
    notifiable.notify_recipients  # Model does the work
  end
end
```

### `_later` and `_now` Convention
```ruby
module Card::Readable
  def mark_as_read_later(user:)
    MarkCardAsReadJob.perform_later(self, user)
  end

  def mark_as_read_now(user:)
    readings.find_or_create_by!(user: user).touch
  end
end
```

### Database-Backed Jobs (Solid Queue, No Redis)
```yaml
# config/recurring.yml
production:
  deliver_bundled_notifications:
    command: "Notification::Bundle.deliver_all_later"
    schedule: every 30 minutes

  auto_postpone_all_due:
    command: "Card.auto_postpone_all_due"
    schedule: every hour at minute 50
```

### Event-Driven Activity System
```ruby
module Eventable
  def track_event(action, creator: Current.user, **particulars)
    board.events.create!(
      action: "#{eventable_prefix}_#{action}",
      creator:, eventable: self,
      particulars:
    )
  end
end
```
