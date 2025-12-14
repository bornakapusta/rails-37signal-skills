---
name: rails-pwa
description: Implement PWA features following 37signals patterns. Use when setting up service workers, push notifications, app badges, offline fallbacks, or installable web apps. Minimal service worker approach.
---

# Rails PWA & Push Notifications - 37signals Patterns

Use this skill when implementing PWA features in applications following 37signals conventions.

## Reference Documentation

For complete patterns and examples, see:
[REFERENCE.md](REFERENCE.md)

## Quick Reference

### Minimal Service Worker
Only handles offline fallback and push notifications:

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
```

### Push Notifications
```javascript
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
```

### Notification Click Opens App
```javascript
self.addEventListener("notificationclick", (event) => {
  event.notification.close()
  const url = new URL(event.notification.data.path, self.location.origin).href
  event.waitUntil(openURL(url))
})
```

### Server-Side Push
Uses `web-push` gem for VAPID-based Web Push API.
