# XML Patching for compatibility

## Patching animals to spawn in Terra biomes
Use the code-template below and create a new file in your mods `Patches` folder. Copy the inner patch operation for every animal you want to spawn in Terra biomes and fill the biome tags with commonalities, like `<SpikeMountains>0.15</SpikeMountains>`. Be sure to delete all empty biome-tag-lines you do not need from the template.

You can also change the patch to put animal commonalities on biomes if you prefer that style.
(If you do not know: There are 2 ways to add spawning rates to plants or animals. Add biome commonalities to animals or animal commonalities to biomes. Both styles work for Terra. You can mix both styles and spawn commonalities will add up.)

**Notice:** This patch will only work if your animal already has the `wildBiomes` tag. If you have an animal that should only spawn in Terra biomes, you can either change the patch to also add that tag or place an empty tag (`<wildBiomes />` or `<wildBiomes></wildBiomes>`) at your animal def.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Patch>

	<Operation Class="PatchOperationFindMod">
		<mods>
			<li>Terra Project</li>
		</mods>
		<match Class="PatchOperationSequence">
			<success>Always</success>
			<operations>

				<li Class="PatchOperationAdd">
					<xpath>/Defs/ThingDef[defName="YOUR_ANIMAL_DEFNAME"]/race/wildBiomes</xpath>
					<value>
						<DesertHighPlains></DesertHighPlains>
						<FrozenLake></FrozenLake>
						<ColdBogDeep></ColdBogDeep>
						<TemperateMeadow></TemperateMeadow>
						<SpikeMountains></SpikeMountains>
						<TidalFlats></TidalFlats>
						<TemperateSwampDeep></TemperateSwampDeep>
						<MangroveForest></MangroveForest>
						<TropicalSwampDeep></TropicalSwampDeep>
						<Savanna></Savanna>
						<Oasis></Oasis>
						<Archipelago></Archipelago>
						<TidalIslands></TidalIslands>
						<VolcanicIsland></VolcanicIsland>
						<TundraSkerries></TundraSkerries>
						<PackIce></PackIce>
						<Atoll></Atoll>
						<CaveOasis></CaveOasis>
						<TunnelworldCave></TunnelworldCave>
						<CaveEntrance></CaveEntrance>
						<InfestedMountains></InfestedMountains>
						<DesertCanyon></DesertCanyon>
					</value>
				</li>
				
				<!-- More of the above patch operation for each animal here -->

			</operations>
		</match>
	</Operation>

</Patch>
```