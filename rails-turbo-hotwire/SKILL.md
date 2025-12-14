---
name: rails-turbo-hotwire
description: Implement Turbo and Hotwire patterns following 37signals conventions. Use when working with Turbo Frames, Turbo Streams, morphing, real-time updates, view helpers that wrap Stimulus, or respond_to blocks with turbo_stream format.
---

# Rails Turbo & Hotwire - 37signals Patterns

Use this skill when implementing Turbo/Hotwire features in applications following 37signals conventions.

## Reference Documentation

For complete patterns and examples, see:
[REFERENCE.md](REFERENCE.md)

## Quick Reference

### Turbo Streams for Partial Updates
```erb
<%# app/views/cards/comments/create.turbo_stream.erb %>
<%= turbo_stream.before [@card, :new_comment],
    partial: "cards/comments/comment",
    locals: { comment: @comment } %>

<%= turbo_stream.update [@card, :new_comment],
    partial: "cards/comments/new",
    locals: { card: @card } %>
```

### Morphing for Complex Updates
```erb
<%= turbo_stream.replace dom_id(@card, :card_container),
    partial: "cards/container",
    method: :morph,
    locals: { card: @card.reload } %>
```

### View Helpers Wrap Stimulus Controllers
```ruby
# app/helpers/clipboard_helper.rb
def button_to_copy_to_clipboard(url, &)
  tag.button class: "btn", data: {
    controller: "copy-to-clipboard tooltip",
    action: "copy-to-clipboard#copy",
    copy_to_clipboard_content_value: url
  }, &
end
```

### TurboFlash for Flash Messages
```ruby
def create
  @comment = @card.comments.create!(comment_params)
  respond_to do |format|
    format.turbo_stream do
      render turbo_stream: [
        turbo_stream.append(:comments, @comment),
        turbo_stream_flash(notice: "Comment added!")
      ]
    end
  end
end
```
