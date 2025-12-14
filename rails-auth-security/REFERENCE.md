# Rails Authentication & Security

Custom passwordless authentication and security patterns from the Fizzy codebase.

## Authentication Without Devise

### Custom Passwordless Magic Link Auth (~150 lines)

```ruby
# app/controllers/concerns/authentication.rb
module Authentication
  extend ActiveSupport::Concern

  included do
    before_action :require_account
    before_action :require_authentication
    helper_method :authenticated?
  end

  class_methods do
    def allow_unauthenticated_access(**options)
      skip_before_action :require_authentication, **options
      before_action :resume_session, **options
    end
  end

  private
    def authenticated?
      Current.identity.present?
    end

    def require_authentication
      resume_session || authenticate_by_bearer_token || request_authentication
    end

    def resume_session
      if session = find_session_by_cookie
        set_current_session session
      end
    end

    def find_session_by_cookie
      Session.find_signed(cookies.signed[:session_token])
    end

    def start_new_session_for(identity)
      identity.sessions.create!(
        user_agent: request.user_agent,
        ip_address: request.remote_ip
      ).tap { |session| set_current_session session }
    end

    def set_current_session(session)
      Current.session = session
      cookies.signed.permanent[:session_token] = {
        value: session.signed_id,
        httponly: true,
        same_site: :lax
      }
    end
end
```

### Simple Session Model

```ruby
# app/models/session.rb
class Session < ApplicationRecord
  belongs_to :identity
end
```

### Magic Link Model

```ruby
# app/models/magic_link.rb
class MagicLink < ApplicationRecord
  CODE_LENGTH = 6
  EXPIRATION_TIME = 15.minutes

  belongs_to :identity

  enum :purpose, %w[sign_in sign_up], prefix: :for, default: :sign_in

  scope :active, -> { where(expires_at: Time.current...) }
  scope :stale, -> { where(expires_at: ..Time.current) }

  before_validation :generate_code, on: :create
  before_validation :set_expiration, on: :create

  def self.consume(code)
    active.find_by(code: Code.sanitize(code))&.consume
  end

  def consume
    destroy
    self
  end
end
```

---

## CSP Configuration: Extensible via ENV

```ruby
# config/initializers/content_security_policy.rb

# Helper to get additional CSP sources from ENV or config.x
sources = ->(directive) do
  env_key = "CSP_#{directive.to_s.upcase}"
  value = if ENV.key?(env_key)
    ENV[env_key]
  else
    config.x.content_security_policy.send(directive)
  end
  # Supports: nil, string, space-separated string, or array
  case value
  when nil then []
  when Array then value
  when String then value.split
  else []
  end
end
```

This allows:
- Base CSP defined in code
- Extensions via ENV vars (`CSP_SCRIPT_SRC="https://cdn.example.com"`)
- Config overrides for multi-tenant SaaS

---

## Key Security Patterns

### Authorization in Models, Not Controllers

```ruby
# Model defines what permission means
class User < ApplicationRecord
  def can_administer_card?(card)
    admin? || card.creator == self
  end

  def can_administer_board?(board)
    admin? || board.creator == self
  end
end

# Controller checks permission
class CardsController < ApplicationController
  before_action :ensure_permission_to_administer_card, only: [:destroy]

  private
    def ensure_permission_to_administer_card
      head :forbidden unless Current.user.can_administer_card?(@card)
    end
end
```

### Modern CSRF Protection

```ruby
# Uses Sec-Fetch-Site header instead of tokens
module RequestForgeryProtection
  SAFE_FETCH_SITES = %w[same-origin same-site]

  def safe_fetch_site?
    SAFE_FETCH_SITES.include?(sec_fetch_site_value) ||
      (sec_fetch_site_value.nil? && api_request?)
  end
end
```

### Block Search Engine Indexing

```ruby
module BlockSearchEngineIndexing
  included do
    after_action :block_search_engine_indexing
  end

  private
    def block_search_engine_indexing
      headers["X-Robots-Tag"] = "none"
    end
end
```

### Bearer Token Authentication for API

```ruby
def authenticate_by_bearer_token
  if token = request.authorization&.match(/^Bearer (.+)$/)&.[](1)
    if access_token = AccessToken.find_by_token(token)
      set_current_session_from_access_token(access_token)
    end
  end
end
```

### Secure Cookie Settings

```ruby
cookies.signed.permanent[:session_token] = {
  value: session.signed_id,
  httponly: true,      # No JS access
  same_site: :lax      # CSRF protection
}
```

---

## What They Avoid

- **No Devise** - Auth is ~150 lines of custom code
- **No Pundit/CanCanCan** - Authorization lives in models
- **No complex role systems** - Just owner/admin/member/system roles
- **No OAuth libraries** - Build only what's needed
