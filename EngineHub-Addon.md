This addon adds several features for both **WorldEdit** and **WorldGuard** plugins. Also the **Outposts** addon requires this addon to work.

> [!NOTE]
> This page is still under review and information is missing.

# WorldGuard Region Protection
Prevents players from claiming (`/k claim`) in WorldGuard regions. Even if a single block overlaps.
Also you can define a radius to prevent players from claiming near WorldGuard regions in [claims.yml](https://github.com/CryptoMorin/KingdomsX/blob/668795b8bb785cf938413b103a4b421a683f0fef/core/src/main/resources/claims.yml#L148-L152).

# WorldGuard Custom Flags
Adds many custom WorldGuard flags.

# WorldEdit Schematic Building Support
You can use WorldEdit schematics for turrets and structures.

# WorldEdit Editing Session Protection
Prevents players from using WorldEdit operations in lands that they cannot build in.

> [!NOTE]
> Due to how the building configs work, you need to run `/k admin schematic setup` for the first time after installing this addon
> and restarting the server to get it working. This will not be required anymore unless you reset your configs.
> This command mainly changes `declartions/building.yml` config's functional points.