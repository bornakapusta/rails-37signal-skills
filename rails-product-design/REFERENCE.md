# Rails Product Design Inferences

Product decisions that emerge from technical patterns in the Fizzy codebase.

## Product Design Inferences

Based on the codebase, here are product decisions that emerge from technical constraints:

### 1. Entropy System (Auto-Postpone)

Cards automatically get "postponed" after inactivity. This is technically simple (a recurring job + a database record) but creates a product feature that keeps todo lists from becoming graveyards.

```ruby
# Simple to implement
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

### 2. State Records Enable Rich UI

Because states are records (not booleans), the UI can show:
- When something happened
- Who did it
- Filter by actor

```erb
<%= "Closed #{time_ago_in_words(card.closed_at)} by #{card.closed_by.name}" %>
```

### 3. Multi-Tenancy via URL

Account ID in URL (`/12345678/boards/...`) makes:
- Deep linking work naturally
- Sharing URLs include context
- No subdomain DNS complexity

### 4. Passwordless Auth

Magic links mean:
- No password reset flows
- No password storage liability
- Works across devices (email is the transfer mechanism)

### 5. Golden Cards (Not Priority Numbers)

Binary "golden" state is simpler than priority numbers. Forces decisions: is this important or not? No priority 1 vs 2 vs 3 debates.

### 6. Database-Backed Everything

No Redis means:
- One fewer infrastructure component
- Transactions work across jobs/cache/websockets
- Simpler backup/restore

---

## Technical Decisions → Product Features

| Technical Choice | Product Benefit |
|------------------|-----------------|
| State as records | Rich activity history, audit trail |
| Entropy/auto-postpone | Self-cleaning todo lists |
| URL-based tenancy | Shareable deep links |
| Magic link auth | Frictionless login |
| Binary golden state | Simple prioritization |
| Database queues | Reliable, transactional |
