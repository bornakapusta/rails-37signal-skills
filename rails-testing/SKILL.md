---
name: rails-testing
description: Write tests following 37signals patterns. Use when writing unit tests, integration tests, system tests, or working with fixtures. Covers Minitest (not RSpec), fixtures (not factories), and test evolution patterns.
---

# Rails Testing - 37signals Patterns

Use this skill when writing tests in applications following 37signals conventions.

## Reference Documentation

For complete patterns and examples, see:
[REFERENCE.md](REFERENCE.md)

## Quick Reference

### Minitest, Not RSpec
```ruby
class CardTest < ActiveSupport::TestCase
  setup do
    Current.session = sessions(:david)
  end

  test "create assigns a number to the card" do
    card = Card.create!(title: "Test", board: boards(:writebook))
    assert_equal accounts("37s").reload.cards_count, card.number
  end
end
```

### Integration Tests for Controllers
```ruby
class Cards::ClosuresControllerTest < ActionDispatch::IntegrationTest
  setup do
    sign_in_as :kevin
  end

  test "create" do
    card = cards(:logo)
    assert_changes -> { card.reload.closed? }, from: false, to: true do
      post card_closure_path(card), as: :turbo_stream
    end
  end
end
```

### Fixtures Over Factories
```yaml
# test/fixtures/cards.yml
logo:
  account: 37s
  board: writebook
  creator: david
  title: "Logo Design"
  number: 1
```

### Test Evolution Patterns
1. **Tests ship with features** - Not TDD, not afterthought, but together
2. **Security fixes include regression tests** - Prove the fix works
3. **Bug fixes are small** - Surgical changes, minimal scope
4. **Refactor toward consistency** - Update old code when patterns emerge
