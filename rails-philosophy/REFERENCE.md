# Rails Philosophy: The 37signals Way

Core principles extracted from the Fizzy codebase analysis.

## Philosophy Overview

The 37signals approach can be summarized as: **"Vanilla Rails is plenty."** They maximize what Rails gives you out of the box, minimize dependencies, and resist abstractions until absolutely necessary.

Core principles:
- **Rich domain models** over service objects
- **CRUD controllers** over custom actions
- **Concerns** for horizontal code sharing
- **Records as state** over boolean columns
- **Database-backed everything** (no Redis)
- **Build it yourself** before reaching for gems

---

## Dependencies & What's Notably Absent

### What They Use

```ruby
# Gemfile

# Core Rails (running edge!)
gem "rails", github: "rails/rails", branch: "main"

# Their Hotwire stack
gem "turbo-rails"
gem "stimulus-rails"
gem "importmap-rails"
gem "propshaft"

# Database-backed infrastructure (NO Redis!)
gem "solid_queue"    # Jobs
gem "solid_cache"    # Caching
gem "solid_cable"    # WebSockets

# Their own gems
gem "geared_pagination"
gem "lexxy"          # Rich text
gem "mittens"        # Email

# Minimal, focused gems
gem "bcrypt"         # Password hashing
gem "rqrcode"        # QR codes
gem "redcarpet"      # Markdown
```

### What's Notably ABSENT

**DO NOT USE:**

| Gem/Pattern | Why They Avoid It |
|-------------|-------------------|
| `devise` | Auth is ~150 lines of custom code. Devise is overkill. |
| `pundit`/`cancancan` | Authorization lives in models (`can_administer_card?`) |
| `dry-rb` gems | Over-engineered for most Rails apps |
| `interactor`/`command` | Service objects are rarely needed |
| `view_component` | ERB partials are fine |
| `sidekiq` | Solid Queue uses the database (no Redis) |
| `redis` | Database-backed everything |
| `elasticsearch` | Custom sharded MySQL full-text search |
| `graphql` | REST with Turbo is sufficient |
| `rspec` | Minitest is simpler and faster |

---

## What They Deliberately Avoid

### No Service Objects

```ruby
# BAD: Service object pattern
class CloseCardService
  def initialize(card, user)
    @card = card
    @user = user
  end

  def call
    @card.transaction do
      @card.create_closure!(user: @user)
      @card.track_event(:closed)
    end
  end
end

# GOOD: Method on model
class Card < ApplicationRecord
  def close(user: Current.user)
    transaction do
      create_closure!(user: user)
      track_event :closed, creator: user
    end
  end
end
```

### No Form Objects (Usually)

```ruby
# Exception: Signup is form-like but still an ActiveModel
class Signup
  include ActiveModel::Model
  include ActiveModel::Attributes
  include ActiveModel::Validations

  attr_accessor :full_name, :email_address, :identity

  validates :email_address, format: { with: URI::MailTo::EMAIL_REGEXP }, on: :identity_creation

  def create_identity
    @identity = Identity.find_or_create_by!(email_address: email_address)
    @identity.send_magic_link for: :sign_up
  end

  def complete
    if valid?(:completion)
      create_account
      true
    end
  end
end
```

### No Decorators/Presenters

View helpers and partials handle presentation:

```ruby
# app/helpers/cards_helper.rb
module CardsHelper
  def card_article_tag(card, **options, &block)
    classes = [
      options.delete(:class),
      ("golden-effect" if card.golden?),
      ("card--postponed" if card.postponed?)
    ].compact.join(" ")

    tag.article(class: classes, **options, &block)
  end
end
```

### No GraphQL

REST with Turbo is sufficient. API is JSON only when needed:

```ruby
def create
  @card.close

  respond_to do |format|
    format.turbo_stream { render_card_replacement }
    format.json { head :no_content }
  end
end
```

---

## Notable Gems They DO Use

While avoiding heavyweight dependencies, these gems made the cut:

| Gem | Purpose |
|-----|---------|
| `geared_pagination` | DHH's cursor-based pagination |
| `propshaft` | Asset pipeline (simpler than Sprockets) |
| `solid_queue` | Database-backed job queue |
| `solid_cache` | Database-backed Rails cache |
| `solid_cable` | Database-backed Action Cable |
| `thruster` | HTTP/2 proxy for Puma |
| `kamal` | Docker deployment |
| `redcarpet` + `rouge` | Markdown + syntax highlighting |
| `rqrcode` | QR code generation |
| `lexxy` | Rich text editor (Basecamp's) |
| `platform_agent` | User agent parsing |
| `web-push` | Push notifications |
| `mission_control-jobs` | Job monitoring UI |
| `autotuner` | Automatic Ruby GC tuning |

### What's NOT in the Gemfile

- No `devise` (custom auth)
- No `pundit`/`cancancan` (simple role checks)
- No `sidekiq` (Solid Queue)
- No `redis` (database for everything)
- No `elasticsearch` (custom sharded search)
- No `view_component` (partials + helpers)
- No `dry-rb` anything
- No `interactor`/`trailblazer` (no service objects)

---

## Summary: The 37signals Way

1. **Start with vanilla Rails** - Don't add abstractions until you feel the pain
2. **Models are rich** - Business logic lives in models, not services
3. **Controllers are thin** - Just orchestration and response formatting
4. **Everything is CRUD** - New resource over new action
5. **State is records** - Not boolean columns
6. **Concerns are compositions** - Horizontal behavior sharing
7. **Build before buying** - Auth, search, jobs - all custom
8. **Database is king** - No Redis, no Elasticsearch
9. **Test with fixtures** - Deterministic, fast, simple
10. **Ship incrementally** - Commit history shows many small changes
11. **Tests ship with features** - Not TDD, not afterthought, but together
12. **Refactor toward consistency** - Establish patterns, then update old code
13. **CSS uses the platform** - Native CSS layers, nesting, OKLCH - no preprocessors
14. **Design tokens everywhere** - CSS variables for colors, spacing, typography

The best code is the code you don't write. The second best is the code that's obviously correct. The 37signals codebase optimizes for both.
