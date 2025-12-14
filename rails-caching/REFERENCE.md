# Rails Caching Patterns

HTTP caching and fragment caching from the Fizzy codebase.

## HTTP Caching Patterns

37signals uses HTTP caching extensively via ETags and conditional GET requests.

### `fresh_when` for Conditional GET

Controllers declare cache dependencies with `fresh_when`:

```ruby
class Cards::AssignmentsController < ApplicationController
  def new
    @assigned_to = @card.assignees.active.alphabetically
    @users = @board.users.active.alphabetically.where.not(id: @card.assignees)
    fresh_when etag: [@users, @card.assignees]  # Returns 304 if unchanged
  end
end

class Cards::WatchesController < ApplicationController
  def show
    fresh_when etag: @card.watch_for(Current.user) || "none"
  end
end

class Boards::ColumnsController < ApplicationController
  def show
    set_page_and_extract_portion_from @column.cards.active.latest
    fresh_when etag: @page.records
  end
end
```

### Global ETags in ApplicationController

```ruby
class ApplicationController < ActionController::Base
  etag { "v1" }  # Bump to bust all caches on deploy
end
```

### Concern-Level ETags

```ruby
module CurrentTimezone
  included do
    etag { timezone_from_cookie }
  end
end

module Authentication
  included do
    etag { Current.identity.id if authenticated? }
  end
end
```

**Why timezone affects caching:**

Pages display times like "Created 2 hours ago" or "Dec 14, 3:00 PM". These are rendered server-side in the user's timezone (via `Time.use_zone`). If you cache the HTML and serve it to everyone:

- User in NYC sees "3:00 PM" ✓
- User in London gets same cached response, sees "3:00 PM" ✗ (should be "8:00 PM")

By including timezone in the ETag:
1. NYC user gets ETag `"abc123-America/New_York"`
2. London user's `If-None-Match` doesn't match → gets fresh response
3. Each timezone gets its own cached version

Same logic for `Current.identity.id` - personalized content ("You commented...") can't be shared across users.

### Complex ETags

```ruby
fresh_when etag: [@board, @page.records, @user_filtering]
fresh_when etag: [@filters, @boards, @tags, @users]
```

---

## Fragment Caching Patterns

### Basic Fragment Cache

```erb
<%# app/views/cards/_container.html.erb %>
<% cache card do %>
  <%= render "cards/card", card: card %>
<% end %>
```

### Collection Caching

```erb
<%# Automatic cache key per item, cached: true enables collection caching %>
<%= render partial: "cards/comments/comment",
           collection: card.comments.preloaded.chronologically,
           cached: true %>
```

### Turbo Cache Exemptions

```erb
<%# Pages that shouldn't be restored from Turbo's page cache %>
<% turbo_exempts_page_from_cache %>
```

### Model Cache Keys

Models automatically generate cache keys via `cache_key_with_version`:

```ruby
# Card includes updated_at, so cache invalidates on any change
cache card  # => "cards/abc123-20241214120000"
```

### Cache Invalidation via `touch: true`

Instead of granular cache keys, they use `touch: true` extensively (16 associations):

```ruby
# When a comment is created, card.updated_at changes → card cache invalidates
belongs_to :card, touch: true    # Comment, Step, Closure, Assignment, Watch
belongs_to :board, touch: true   # Column, Access
belongs_to :comment, touch: true # Reaction
```

This is intentionally simple:
- **Accept the cache churn** - cards change often anyway
- **No Russian doll complexity** - whole card cached, not nested fragments
- **Predictable invalidation** - any child change busts parent cache

### Avatar Caching (Redirect-Based URLs)

Avatars use a redirect pattern for HTTP caching:

```ruby
# app/controllers/users/avatars_controller.rb
def show
  if @user.avatar.attached?
    # Redirect to blob URL (which has its own caching)
    redirect_to rails_blob_url(@user.avatar_thumbnail, disposition: "inline")
  elsif stale? @user, cache_control: cache_control
    # Render SVG initials, cached via ETags
    render_initials
  end
end

def cache_control
  if @user == Current.user
    {}  # No caching for your own avatar (might change it)
  else
    { max_age: 30.minutes, stale_while_revalidate: 1.week }
  end
end
```

Avatar variants are pre-processed on upload:

```ruby
# app/models/user/avatar.rb
has_one_attached :avatar do |attachable|
  attachable.variant :thumb, resize_to_fill: [256, 256], process: :immediately
end
```

### Dynamic SVG with ERB (`.svg.erb`)

Initials are rendered as SVG - a neat trick using Rails view rendering:

```erb
<%# app/views/users/avatars/show.svg.erb %>
<svg viewBox="0 0 512 512" class="avatar" aria-hidden="true">
  <rect width="100%" height="100%" rx="50"
        fill="<%= avatar_background_color(@user) %>" />
  <text x="50%" y="50%" fill="#FFFFFF" text-anchor="middle" dy="0.35em"
        font-size="230" font-weight="800">
    <%= @user.initials %>
  </text>
</svg>
```

Benefits:
- **Cacheable** - HTTP caching works (ETags from user record)
- **Dynamic** - Color computed from user ID via CRC32
- **No image processing** - pure vector graphics
- **Accessible** - `aria-hidden` since avatar is decorative

---

## Key Patterns

1. **ETags for conditional GET** - `fresh_when` returns 304 when unchanged
2. **Global cache version** - Bump `etag { "v1" }` on deploy
3. **Timezone in ETags** - Different timezones get different caches
4. **`touch: true` for invalidation** - Simple cascade, accept churn
5. **Collection caching** - `cached: true` for render collections
6. **SVG for dynamic graphics** - Cacheable, no image processing
