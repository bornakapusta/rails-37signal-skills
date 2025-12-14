---
name: rails-auth-security
description: Implement authentication and security following 37signals patterns. Use when building login systems, magic link auth, session management, authorization checks, CSP configuration, CSRF protection, or API authentication. No Devise, no Pundit.
---

# Rails Authentication & Security - 37signals Patterns

Use this skill when implementing authentication or security features in applications following 37signals conventions.

## Reference Documentation

For complete patterns and examples, see:
[REFERENCE.md](REFERENCE.md)

## Quick Reference

### Passwordless Magic Link Auth (~150 lines)
No Devise. Custom magic link authentication:

```ruby
module Authentication
  def require_authentication
    resume_session || authenticate_by_bearer_token || request_authentication
  end

  def start_new_session_for(identity)
    identity.sessions.create!(
      user_agent: request.user_agent,
      ip_address: request.remote_ip
    ).tap { |session| set_current_session session }
  end
end
```

### Authorization in Models, Not Controllers
No Pundit/CanCanCan. Simple permission methods on models:

```ruby
class User < ApplicationRecord
  def can_administer_card?(card)
    admin? || card.creator == self
  end
end

# Controller checks permission
before_action :ensure_permission_to_administer_card, only: [:destroy]

def ensure_permission_to_administer_card
  head :forbidden unless Current.user.can_administer_card?(@card)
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
