# Multiplayer

Cozy CIT works on servers. The one rule: **the server and every client must have the same packs**, because both sides build their block list from the packs they find.

## Server setup

1. Install the mod on the server (NeoForge, or Fabric + Fabric API) as usual.
2. Create a `resourcepacks` folder in the **server** directory if it doesn't exist.
3. Put the same pack `.zip` files there that your players will use.
4. Start the server. The log shows the same `[CIT]` lines as the client — check that the pack count matches what you expect.

The server doesn't render anything, but it still needs the packs: they're what tells it which blocks exist.

## Client setup

Every player installs the mod and **the same set of packs** in their own `resourcepacks` folder.

If a client's pack set doesn't match the server's, the two sides disagree about which blocks exist and the client will be rejected when joining, with a registry mismatch error. Adding a pack on the server means every player has to add it too.

## Practical advice

- Decide the pack set before the world gets built, and keep it stable. Removing a pack later deletes that pack's furniture from the world.
- Distribute the exact same pack files to everyone (same version), rather than telling people to "download Mizuno's pack" and hoping they get the same one.
- A server resource pack (`resource-pack=` in `server.properties`) is a separate thing and doesn't replace this — the files have to be in each client's `resourcepacks` folder for the mod to read them.

## Verified

A dedicated server has been tested with all five packs: 1,956 blocks registered, no errors, normal startup time.
