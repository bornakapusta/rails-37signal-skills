---
name: rails-caching
description: Implement caching following 37signals patterns. Use when adding HTTP caching, ETags, fragment caching, conditional GET requests, cache invalidation with touch, or collection caching. Covers fresh_when, stale?, and cache helpers.
---

# Rails Caching - 37signals Patterns

Use this skill when implementing caching in applications following 37signals conventions.

## Reference Documentation

For complete patterns and examples, see:
[REFERENCE.md](REFERENCE.md)

## Quick Reference

### `fresh_when` for Conditional GET
```ruby
class Cards::AssignmentsController < ApplicationController
  def new
    @assigned_to = @card.assignees.active.alphabetically
    @users = @board.users.active.alphabetically
    fresh_when etag: [@users, @card.assignees]  # Returns 304 if unchanged
  end
end
```

### Global ETags in ApplicationController
```ruby
class ApplicationController < ActionController::Base
  etag { "v1" }  # Bump to bust all caches on deploy
end
```

### Timezone in ETags (Important!)
```ruby
module CurrentTimezone
  included do
    etag { timezone_from_cookie }
  end
end
```
Different timezones get different caches because times are rendered server-side.

### Cache Invalidation via `touch: true`
```ruby
belongs_to :card, touch: true    # Comment, Step, Closure
belongs_to :board, touch: true   # Column, Access
```
Simple cascade - any child change busts parent cache.

### Fragment Caching
```erb
<% cache card do %>
  <%= render "cards/card", card: card %>
<% end %>

<%# Collection caching %>
<%= render partial: "comments/comment",
           collection: @comments,
           cached: true %>
```
