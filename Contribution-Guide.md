To contribute, you will need to fork this project. Follow [this guide](https://guides.github.com/activities/forking/) to do that.

# Code
Todo

# Appraisals
Appraisals are the point of this mod. Currently, only item appraisals are supported. Block, entity and fluid support is planned.

The appraisals are present in `src\main\resources\lang\en_us.json` with the format of `"appraisal.<type>.minecraft.<name>.<line>": "<appraisal>",`

The first line of an appraisal should be in the form of `<adjective> <noun>`.

## Items
Normal items should have their JSON keys be `appraisal.item.minecraft.<name>`.

## Block items
Block items should have their JSON keys be `appraisal.block.minecraft.<name>`. This is for future block appraisal support.

Stairs will automatically take the appraisal of their base block. Slabs and walls, however, will not. This is a Minecraft thing, all issues about it will be marked with `Minecraft Bug`.

## Spawn eggs
Spawn eggs are not supported yet.

## Filled buckets
Buckets are not supported yet.
