To contribute, you will need to fork this project. Follow [this guide](https://guides.github.com/activities/forking/) to do that.

# Code
Todo

# Appraisals
Appraisals are the point of this mod. They can be previewed in the inventory or with the /appraisal command.

The appraisals are present in `src\main\resources\lang\en_us.json` with the format of `"appraisal.<type>.minecraft.<name>.<line>": "<appraisal>",`

The first line of an appraisal should be in the form of `<adjective> <noun>`.

## Items
Normal items should have their JSON keys be `appraisal.item.minecraft.<name>`.

### Block items
Block items should have their JSON keys be `appraisal.block.minecraft.<name>`. This is for future block appraisal support.

Stairs will automatically take the appraisal of their base block. Slabs and walls, however, will not. This is a Minecraft thing, all issues about it will be marked with `Minecraft`.

### Filled buckets
Buckets should have their JSON keys be `appraisal.fluid.minecraft.<name>`. This is for future fluid support.

### Spawn eggs
Spawn eggs are not supported yet. Their JSON keys will likely be `appraisal.entity.minecraft.<name>` for future entity support.
