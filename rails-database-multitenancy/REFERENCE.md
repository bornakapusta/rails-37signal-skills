# Rails Database & Multi-Tenancy

URL-based multi-tenancy, database patterns, and configuration from the Fizzy codebase.

## Multi-Tenancy Deep Dive

URL-based multi-tenancy: `/{account_id}/boards/...`

### The Middleware Pattern

```ruby
# config/initializers/tenanting/account_slug.rb
module AccountSlug
  PATTERN = /(\d{7,})/  # 7+ digit account IDs
  PATH_INFO_MATCH = /\A(\/#{AccountSlug::PATTERN})/

  class Extractor
    def call(env)
      request = ActionDispatch::Request.new(env)

      if request.path_info =~ PATH_INFO_MATCH
        # Move /{account_id} from PATH_INFO to SCRIPT_NAME
        # Rails thinks it's "mounted" at this path
        request.engine_script_name = request.script_name = $1
        request.path_info = $'.empty? ? "/" : $'
        env["fizzy.external_account_id"] = $2.to_i
      end

      if env["fizzy.external_account_id"]
        account = Account.find_by(external_account_id: env["fizzy.external_account_id"])
        Current.with_account(account) { @app.call env }
      else
        Current.without_account { @app.call env }
      end
    end
  end
end
```

**Benefits:**
- No subdomain DNS complexity
- Deep links work naturally
- `Current.account` available everywhere
- URL helpers auto-include account prefix

---

## Database Patterns

### UUIDs Everywhere

```ruby
create_table "cards", id: :uuid do |t|
  t.uuid "account_id", null: false
  t.uuid "board_id", null: false
  t.uuid "creator_id", null: false
end
```

### Every Model Has `account_id`

```ruby
class Comment < ApplicationRecord
  belongs_to :account, default: -> { card.account }
end
```

### No Foreign Keys

Constraints removed for flexibility:

```ruby
class RemoveAllForeignKeyConstraints < ActiveRecord::Migration[8.2]
  def change
    # All foreign keys removed
  end
end
```

### Simple Migrations

```ruby
class AddPurposeToMagicLinks < ActiveRecord::Migration[8.2]
  def change
    add_column :magic_links, :purpose, :string, default: "sign_in"
  end
end
```

---

## Configuration & Environment

### ENV Pattern: Fetch with Defaults

```ruby
# Use ENV.fetch with sensible defaults
ENV.fetch("PORT", 3000)
ENV.fetch("SMTP_PORT", "587").to_i
ENV.fetch("MULTI_TENANT", "true")
ENV.fetch("DATABASE_ADAPTER", saas? ? "mysql" : "sqlite")

# Only use ENV[] (no default) for optional values
ENV["MYSQL_PASSWORD"]
ENV["VAPID_PRIVATE_KEY"]
```

### Database Configuration: Multiple Databases

```yaml
# config/database.mysql.yml
default: &default
  adapter: trilogy
  host: <%= ENV.fetch("MYSQL_HOST", "127.0.0.1") %>
  port: <%= ENV.fetch("MYSQL_PORT", "3306") %>
  pool: 50
  timeout: 5000

production:
  primary:
    <<: *default
    database: fizzy_production
  cable:
    <<: *default
    database: fizzy_production_cable
  queue:
    <<: *default
    database: fizzy_production_queue
  cache:
    <<: *default
    database: fizzy_production_cache
```

Separate databases for:
- **Primary** - Main app data
- **Cable** - ActionCable/WebSocket messages
- **Queue** - Solid Queue jobs
- **Cache** - Solid Cache data

### SQLite for Simple Deployments

```yaml
# config/database.sqlite.yml
production:
  primary:
    adapter: sqlite3
    database: storage/production.sqlite3
    pool: 5
```

### Dynamic Database Selection

```ruby
# lib/fizzy.rb
module Fizzy
  def db_adapter
    @db_adapter ||= DbAdapter.new ENV.fetch("DATABASE_ADAPTER", saas? ? "mysql" : "sqlite")
  end
end

# config/database.yml
<%= ERB.new(File.read("config/database.#{Fizzy.db_adapter}.yml")).result %>
```

### Minimal Logging

Almost no explicit logging in app code:

```ruby
# Only 2 logging calls in entire app/models:
Rails.logger.error error
Rails.logger.error error.backtrace.join("\n")
```

Let Rails handle logging. Don't litter code with log statements.

### Configuration via Initializers

```ruby
# config/initializers/multi_tenant.rb
Rails.application.configure do
  config.after_initialize do
    Account.multi_tenant = ENV["MULTI_TENANT"] == "true" || config.x.multi_tenant.enabled == true
  end
end
```

### Important ENV Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `DATABASE_ADAPTER` | `sqlite`/`mysql` | Database type |
| `MULTI_TENANT` | `true` | Enable multi-tenancy |
| `SMTP_ADDRESS` | - | SMTP server |
| `MAILER_FROM_ADDRESS` | `support@fizzy.do` | From address |
| `ACTIVE_STORAGE_SERVICE` | `local` | Storage backend |
| `DISABLE_SSL` | `false` | Disable SSL in prod |
| `SOLID_QUEUE_IN_PUMA` | - | Run jobs in web process |

---

## Key Patterns

1. **URL-based multi-tenancy** - Path prefix, not subdomain
2. **UUIDs for IDs** - Globally unique, no collisions
3. **`account_id` on every model** - Data isolation
4. **No foreign keys** - Flexibility over constraint enforcement
5. **Multiple databases** - Separate queue, cache, cable
6. **ENV.fetch with defaults** - Clear required vs optional config
