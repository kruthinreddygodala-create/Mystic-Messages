```javascript
// Background push handler for Mystic Messages.
// Place this file in the root of your GitHub repository next to index.html.
importScripts('https://www.gstatic.com/firebasejs/11.6.1/firebase-app-compat.js');
importScripts('https://www.gstatic.com/firebasejs/11.6.1/firebase-messaging-compat.js');

firebase.initializeApp({
    apiKey: "AIzaSyAS7K6PBINFyEN5np4ZJFHSwap9tjT7wEI",
    authDomain: "mystic-messages-bd9c2.firebaseapp.com",
    projectId: "mystic-messages-bd9c2",
    storageBucket: "mystic-messages-bd9c2.firebasestorage.app",
    messagingSenderId: "1095469500148",
    appId: "1:1095469500148:web:f8d54b7ed3ef97c1c340a1",
    measurementId: "G-L0JX20H6D3"
});

const messaging = firebase.messaging();

// Handle data-only FCM messages sent by worker.js
messaging.onBackgroundMessage((payload) => {
    const data = payload?.data || {};
    const title = data.title || 'Mystic Messages';
    const body = data.body || 'You have a new notification';
    const tag = data.tag || 'mystic-msg';
    const isCall = data.kind === 'call';

    self.registration.showNotification(title, {
        body,
        tag,
        renotify: true,
        requireInteraction: isCall,
        data: { url: '/Mystic-Messages/' }
    });
});

self.addEventListener('notificationclick', (event) => {
    event.notification.close();
    const targetUrl = event.notification.data?.url || '/Mystic-Messages/';
    event.waitUntil(
        clients.matchAll({ type: 'window', includeUncontrolled: true }).then((windowClients) => {
            for (const client of windowClients) {
                if (client.url.includes('/Mystic-Messages') && 'focus' in client) {
                    return client.focus();
                }
            }
            if (clients.openWindow) return clients.openWindow(targetUrl);
        })
    );
});
```
