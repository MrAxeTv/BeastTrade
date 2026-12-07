# Installation

The initial preview targets Paper 1.21.4 or newer with BeastLib 1.6.32 and the Java runtime required by that Paper build, with Java 21 as the baseline. Use a matching Paper server for staging. The recorded checks cover automated SQLite transactions and settlement scenarios. Live gameplay, client theme alignment, and remote MySQL validation are pending. Folia and legacy 1.8 are outside the preview's support scope.

1. Stop the server and install the BeastTrade server JAR and [BeastLib](https://modrinth.com/plugin/beastlib) in `plugins/`.
2. Start the server once. Review the generated files under `plugins/BeastTrade/` and start with SQLite.
3. Enable the providers you want after reading [Integrations](integrations.md). Vault requires a working economy provider. Native BeastTokens wallet trades require the checked trading capability.
4. Sign in as two non-operator players with `BeastTrade.Use`. Run `/trade <player>`, accept the request, and try a small item exchange. Change an offer after a confirmation to verify the reset.
5. Cancel a trade in staging and check the returned item or `/trade claim`. Staff can review `/trade history` and the [recovery procedures](recovery.md).

The default menu uses ordinary Minecraft items. Optional [resource-pack themes](menus-and-themes.md) must match the configured layout and client version. Configuration changes affecting storage, commands, or hook registration require a restart. See [Configuration and reload](configuration.md) before changing an active server.
