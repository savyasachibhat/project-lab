# Live Order Tracker

A food-order tracker where orders auto-progress server-side (Placed → Confirmed → Preparing →
Out for delivery → Delivered) and every connected browser tab stays in sync live over Socket.io —
no polling. Built with optimistic UI for placing/cancelling orders and reconnect-resync logic for
when the socket drops. React (not Angular), to show comfort outside the primary stack.

**Stack:** React (Vite), Node/Express, Socket.io

**Repo:** https://github.com/savyasachibhat/ui-live-order-tracker

![screenshot](screenshot.png)

*(Two real orders placed live during capture — the first auto-progressed all the way to
"Delivered" while the second was still at "Placed", showing the server-side auto-progression in
a single frame.)*
