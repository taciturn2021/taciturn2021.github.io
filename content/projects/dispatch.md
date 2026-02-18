---
title: "Dispatch"
description: "Bun-powered multi-channel notification system with Redis-backed queues, retries, deduplication, and a channel router."
cover:
  image: "/assets/img/notif.png"
  alt: "Dispatch notification system"
links:
  - icon: github
    name: Repository
    url: "https://github.com/taciturn2021/dispatch"
  - icon: external
    name: Demo
    url: "https://www.linkedin.com/posts/taciturn2021_redis-bun-typescript-activity-7417165229652062208-91gU?utm_source=share&utm_medium=member_desktop&rcm=ACoAAEXIkGwBQU5OXxppDdiXVOKZjsqcoC5cJmE"
weight: 10
featured: true
---

A real-time notification delivery system supporting Email, Discord, and more with intelligent rate limiting, retry logic, and user preferences.

Key ideas:
- Redis-backed job queues per channel for reliability
- Pub/Sub for real-time delivery
- Sorted set retry scheduling (delayed retries / backoff)
- Deduplication keys with TTL to prevent duplicate sends
