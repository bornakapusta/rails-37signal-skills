# Rails PWA & Push Notifications

Progressive Web App setup and push notifications from the Fizzy codebase.

## PWA & Push Notifications

### Minimal Service Worker

```javascript
// app/views/pwa/service_worker.js
self.addEventListener('fetch', (event) => {
  if (event.request.method !== 'GET') return

  if (event.request.destination === 'document') {
    event.respondWith(
      fetch(event.request, { cache: 'no-cache' })
        .catch(() => caches.match(event.request))  // Offline fallback
    )
  }
})

// Push notifications
self.addEventListener("push", async (event) => {
  const data = await event.data.json()
  event.waitUntil(Promise.all([
    showNotification(data),
    updateBadgeCount(data.options)
  ]))
})

// App badge count
async function updateBadgeCount({ data: { badge } }) {
  return self.navigator.setAppBadge?.(badge || 0)
}

// Notification click opens app
self.addEventListener("notificationclick", (event) => {
  event.notification.close()
  const url = new URL(event.notification.data.path, self.location.origin).href
  event.waitUntil(openURL(url))
})
```

### Web Push Gem

Uses `web-push` gem for server-side push:

```ruby
# Gemfile
gem "web-push"
```

---

## Key Features

1. **Minimal service worker** - Only handles offline fallback and push
2. **Native push notifications** - Web Push API with VAPID
3. **App badge** - Shows unread count on app icon
4. **Deep links** - Notification click opens specific URL
