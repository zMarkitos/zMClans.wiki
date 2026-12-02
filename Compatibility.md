# Compatibility

- Paper 1.20+
- Purpur 1.20+
- Minecraft 1.20, 1.20.6 and 1.21+
- Java 21+

Clan data is cached locally in the server process. Multiple servers sharing MySQL do not automatically synchronize their caches.

Database migrations are additive and preserve existing records.