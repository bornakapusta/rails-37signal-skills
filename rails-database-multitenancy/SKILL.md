---
name: rails-database-multitenancy
description: Implement multi-tenancy and database patterns following 37signals conventions. Use when setting up URL-based multi-tenancy, account scoping, middleware, UUIDs, multiple databases, or ENV configuration. Path prefix tenancy, not subdomains.
---

# Rails Database & Multi-Tenancy - 37signals Patterns

Use this skill when implementing multi-tenancy or database patterns in applications following 37signals conventions.

## Reference Documentation

For complete patterns and examples, see:
[REFERENCE.md](REFERENCE.md)

## Quick Reference

### URL-Based Multi-Tenancy
Account ID in URL path: `/{account_id}/boards/...`

```ruby
module AccountSlug
  class Extractor
    def call(env)
      request = ActionDispatch::Request.new(env)

      if request.path_info =~ PATH_INFO_MATCH
        # Move /{account_id} from PATH_INFO to SCRIPT_NAME
        request.engine_script_name = $1
        env["fizzy.external_account_id"] = $2.to_i
      end

      Current.with_account(account) { @app.call env }
    end
  end
end
```

### Every Model Has `account_id`
```ruby
class Comment < ApplicationRecord
  belongs_to :account, default: -> { card.account }
end
```

### Multiple Databases (No Redis)
```yaml
production:
  primary:
    database: fizzy_production
  cable:
    database: fizzy_production_cable
  queue:
    database: fizzy_production_queue
  cache:
    database: fizzy_production_cache
```

### ENV Pattern: Fetch with Defaults
```ruby
ENV.fetch("PORT", 3000)
ENV.fetch("MULTI_TENANT", "true")
ENV.fetch("DATABASE_ADAPTER", saas? ? "mysql" : "sqlite")
```
