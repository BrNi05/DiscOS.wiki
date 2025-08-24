# The core concept of DiscOS

DiscOS was designed to be as networking-friendly as possible from the ground up. Unlike SSH or other remote connection solutions, DiscOS requires **no open ports**, so there’s usually no need to modify firewall rules, and in most cases, **no network setup is required** at all.

On startup, DiscOS immediately establishes a secure outbound connection (a WebSocket) to the Discord servers, which is typically allowed by firewall configurations.

> All data transferred using Discord API and via the CDN is encrypted.

For additional details on networking and security, see the [external backend documentation](https://github.com/BrNi05/DiscOS/wiki/External-backend-mode).

# Some more network and security philosophy

Providing proper security for open ports is never a trivial task, and the same goes for securing an SSH server. Remote desktop servers face similar challenges. Even if the connection itself is secure, other limitations may arise - for example, lack of user account separation, or compatibility issues as Linux display systems evolve (X11 vs Wayland), which can render some remote access solutions limited or unusable.

File transfer is an even more complex challenge, since it involves not just securing the channel, but also handling paths, permissions, file types, integrity, and more. It would be ideal to have a single tool that provides all the features needed to manage your server - and that’s exactly what DiscOS offers.

Another key aspect is Discord itself - a massive and constantly evolving platform. The security of DiscOS relies heavily on Discord’s own security. With millions of bots built on Discord.js (the most popular library for interacting with the Discord API) and countless daily users, Discord and Discord.js provide a solid and trustworthy foundation for DiscOS.