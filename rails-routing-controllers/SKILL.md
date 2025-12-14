---
name: rails-routing-controllers
description: Design Rails routes and controllers following 37signals patterns. Use when creating routes, controllers, nested resources, API endpoints, or controller concerns. Covers CRUD-centric routing, thin controllers, resource scoping concerns, and response formats.
---

# Rails Routing & Controllers - 37signals Patterns

Use this skill when designing routes and controllers in applications following 37signals conventions.

## Reference Documentation

For complete patterns and examples, see:
[REFERENCE.md](REFERENCE.md)

## Quick Reference

### Everything is CRUD
Every action maps to a CRUD verb. When something doesn't fit, create a new resource:

```ruby
# BAD: Custom actions on existing resource
resources :cards do
  post :close
  post :reopen
end

# GOOD: New resources for each state change
resources :cards do
  resource :closure      # POST to close, DELETE to reopen
  resource :goldness     # POST to gild, DELETE to ungild
  resource :watch        # POST to watch, DELETE to unwatch
end
```

### Thin Controllers, Rich Models
Controllers just orchestrate. Business logic lives in models:

```ruby
# GOOD: Controller just orchestrates
class Cards::ClosuresController < ApplicationController
  include CardScoped

  def create
    @card.close  # All logic in model
    respond_to do |format|
      format.turbo_stream { render_card_replacement }
      format.json { head :no_content }
    end
  end
end
```

### Scoping Concerns
Reusable concerns for nested resources:

```ruby
module CardScoped
  extend ActiveSupport::Concern

  included do
    before_action :set_card, :set_board
  end

  private
    def set_card
      @card = Current.user.accessible_cards.find_by!(number: params[:card_id])
    end
end
```
