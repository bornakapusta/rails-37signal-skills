# Rails Testing Patterns

Minitest, fixtures, and code evolution patterns from the Fizzy codebase.

## Testing Approach

### Minitest, Not RSpec

```ruby
# test/models/card_test.rb
class CardTest < ActiveSupport::TestCase
  setup do
    Current.session = sessions(:david)
  end

  test "create assigns a number to the card" do
    card = Card.create!(title: "Test", board: boards(:writebook), creator: users(:david))
    assert_equal accounts("37s").reload.cards_count, card.number
  end

  test "closed" do
    assert_equal [cards(:shipping)], Card.closed
  end
end
```

### Integration Tests for Controllers

```ruby
# test/controllers/cards/closures_controller_test.rb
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

  test "destroy as JSON" do
    card = cards(:shipping)
    assert card.closed?

    delete card_closure_path(card), as: :json

    assert_response :no_content
    assert_not card.reload.closed?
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
  status: published

shipping:
  account: 37s
  board: writebook
  creator: david
  title: "Shipping"
  number: 2
  status: published
```

---

## Code Evolution Patterns

Analysis of the git history reveals how 37signals code evolves over time.

### Tests Ship With Features (Not TDD, Not Afterthought)

Tests are included in the same commit as features. Not strict TDD, but tests aren't added later either:

```
commit fa118a7 - "Add validation for the join code usage limit"
  app/models/account/join_code.rb                         |  3 +++
  app/controllers/account/join_codes_controller.rb        |  7 +++++--
  test/controllers/accounts/join_codes_controller_test.rb | 10 ++++++++++
```

The commit message focuses on the feature, but the test is there.

### Security Fixes Include Regression Tests

```ruby
# commit 83360ec - "Escape the names used to generate system comments"

# The fix:
def creator_name
  h event.creator.name  # ERB::Util.h for escaping
end

# The test (same commit):
test "escapes html in comment body" do
  users(:david).update! name: "<em>Injected</em>"
  @card.toggle_assignment users(:kevin)

  comment = @card.comments.last
  html = comment.body.body.to_html
  assert_includes html, "&lt;em&gt;Injected&lt;/em&gt;"  # Escaped!
  refute_includes html, "<em>Injected</em>"              # Not raw!
end
```

### Large Features Are Comprehensive

The storage tracking feature (commit 761d0b4) shipped with:
- 11 new model/concern files
- 2 jobs
- 2 migrations
- 7 test files with 1015+ lines of tests

All in one commit. Features ship complete.

### Refactoring Is Incremental

Logic gets moved to better locations over time:

```ruby
# Before: Controller concern checking environment
module SetTenant
  def single_tenant?
    ENV.fetch("SINGLE_TENANT", "false") == "true"
  end
end

# After: Model concern with class method
module MultiTenant
  class_methods do
    def accepting_signups?
      ENV.fetch("MULTI_TENANT", "true") == "true" || Account.none?
    end
  end
end
```

The pattern: **Start simple, extract when patterns emerge**.

### Consistency Refactors

When a pattern is established, older code gets updated to match:

```ruby
# commit 5cfe693 - "Change reaction admin permission check to be in-line with other controllers"

# Before: Inline permission check
def destroy
  @reaction = @comment.reactions.find(params[:id])
  if Current.user != @reaction.reacter
    head :forbidden
  else
    @reaction.destroy
  end
end

# After: Matches pattern from other controllers
before_action :set_reaction, only: [:destroy]
before_action :ensure_permision_to_administer_reaction, only: [:destroy]

def destroy
  @reaction.destroy
end

private
  def set_reaction
    @reaction = @comment.reactions.find(params[:id])
  end

  def ensure_permision_to_administer_reaction
    head :forbidden if Current.user != @reaction.reacter
  end
```

### Commit Message Patterns

Commit messages are concise and focus on the "what":

- `Add validation for the join code usage limit`
- `Escape the names used to generate system comments`
- `Wrap join code redemption in a lock`
- `Remove redundant include`
- `Refactor: use idiomatic .last instead of .order(:desc).first`

Not:
- ~~`[FIZZY-1234] Add validation for join code usage limit to prevent integer overflow errors when users enter extremely large numbers`~~

### Bug Fixes Are Small

Race condition fix (commit c8a5d01) touched 1 file, 2 lines:

```ruby
# Before
def redeem_if(&block)
  yield if redeemable?
end

# After
def redeem_if(&block)
  with_lock { yield if redeemable? }
end
```

---

## What This Tells Us

1. **Ship complete features** - Code + tests + migrations in one commit
2. **Refactor toward consistency** - When you establish a pattern, update old code
3. **Keep fixes small** - Bug fixes should be surgical
4. **Tests prove the fix** - Security/bug fixes include regression tests
5. **Start simple, extract later** - Don't over-engineer upfront
