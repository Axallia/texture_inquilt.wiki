## What Axalla's Texture Inquilt is?
Texture Inquilt is a fairly powerful tool, allowing the both slicing atlases into individual textures, and stitching other textures into single atlases, using cut and sew pattern configs, some primitive macros, and a console interface.
You could combine all textures you want into a single atlas, modify them all at once, and then slice them all back.<br>
_Also while it was initially designed with minecraft in mind, it really doesn't have anything minecraft-specific in it, so it's just a general texture stitching&slicing tool._


## How to use it

Before we start on the command and the formats, I want to clarify that when I refer to a cut pattern config, I mean a file within [cut_configurations](cut_configurations/) folder with a `.cut` file extension, and similarly, when I refer to a sew pattern config, I mean a file within [sew_configurations](sew_configurations/) folder with a `.sew` file extension.<br>
Also, when I refer to a "main" folder, I mean either [cut_configurations](cut_configurations/) or [sew_configurations](sew_configurations/) folders. And similarly, when I refer to a "subfolder", I mean a folder that lies within a "main" folder.

### The commands
- `> commandslist`<br>
Shows a list of avalible commands, followed by a short description.
<br> <br>
- !!!`> ls` `[optional]<filter flag>` `[optional]<regex filter>`:<br>
Shows the list of avalible `cut/sew pattern configs`, and subfolders.<br>

  The filter flag may either be `--cut` (or just `-c`) to only show specifically cut configs/subfolders, or `--sew` (or just `-s`) to only show specifically sew configs/subfolders, or mitigated to show both. 

  Examples: <br>
  `ls --cut` - shows all of the cut pattern configs <br>
  `ls --sew` - shows all of the sew pattern configs <br>
  `ls` - shows all of the pattern configs, both cut and sew <br>
  `ls -c flowers/` - shows all of the cut pattern configs, within the `flowers` **subfolder**.<br>
  __NOT__ to be confused with:<br>
  `ls -c flowers` - shows all of the cut pattern configs, in the **main folder**, that have `flowers` in their name _(more specifically that has a regex pattern within it's file name)_.<br>
  `ls -c flowers/red` - shows all of the cut pattern configs, within the `flowers` subfolder, that have `red` within their file name.<br>
  `ls -c flower_.*_red` - shows all of the cut pattern configs in the main folder, which name contains `flower_`, followed any amount of any characters, followed by `_red`.
<br> <br>
- !!!`> cut` `<cut pattern config name/path>`<br>
Uses the specified cut pattern config, to slice the specifed with it atlas into individual textures, and exports it using the export path. Again, from that config.<br>
Examples:<br>
`cut pink_flowers` - uses the `pink_flowers.cut` pattern config, within the main folder.<br>
`cut flowers/pink` uses the `pink.cut` pattern config within `flowers` subfolder.
<br> <br>
- !!!`> sew` `<sew pattern config name/path>`<br>
Uses the specified sew pattern config, to stitch individual textures into a single atlas.<br>
Examples:<br>
`sew all_bricks` - uses the `all_bricks.sew` config within the main subfolder.<br> 
`sew bricks/all` - uses the `all.sew` config within the `bricks` subfolder.
<br> <br>
- `> exit`<br>
blows up your computer. (joking; self-explanatory, just exists the program in a non-violent way)

### General Pattern Config format
The pattern configs are used to specify the texture/base directory to grab textures from, it's size, size of tiles, and regions. <br>

**Texture** specifies the abolute or relative path to the texture to get processed.<br>
The path is relative for the root folder of the script (aka the folder containing [`main.py`](main.py))<br>
● **(** This field is exclusive for Cut pattern configs **)**

**Base Directory** specifies the abolute or relative path to the folder containing the textures to get processed.<br>
The path, just like the Texture path, is relative for the root folder of the script.<br>
● **(** This field is exclusive for Sew pattern configs **)**

!!!**Tile Size** specifies the size of tiles by which final tile coordinates are calculated, and the default size of the tile when it's cut out (for Cut patten configs)



**Region** consists of an ordered list of parameters, including:<br>
\- base tile name _(which for each tile will be modified with \*variation)_<br>
\- tile size (only used for Cut parttern configs, just changes the size of the saved texture and nothing more, ignored for Sew pattern configs)<br>
\- flags (which may affect the save mode and \*variation)<br>
\- list of specific tile coordinates and/or coordinate ranges.<br>
● _(In the context of Cut pattern configs)_ It describes how, and which section of the texture, should be cut down, and saved under which names. <br>
● _(In the context of Sew pattern configs)_ It describes how, and which textures should get loaded, and placed at which positions. <br>
_*(more on what variation is later)_
>Note: If base tile name is `_` (underscore), it's "compiled" to an empty string.

**Lists** are named lists of strings, that may be used as part of \*variation in regions for tile names.<br>
If name of a list is not specified, it defaults to `null`.<br>
_*(more on what variation is later)_
>Note: If list entry value is `_` (underscore), it's "compiled" to an empty string.

The general format is this:

    (for cut configs)
    texture: <texture_path.png>

    (for sew configs)
    base_directory: <path_to_folder_containing_the_textures/>

    [optional] list [optional]<name>: [ <a_string>, ... ]
    ...

    [optional] grid_dimensions: <width>x<height>
    [optional] tile_size: <width>x<height>

    regions: {
        <base_name> [optional]<size (<width>x<height>)> [optional]<flags> [<tile_coordinate>/<tile_coordinate_range>, ...] [optional]<start_index>
        ...
    }

    export: <directory/>

All of this can be specified in any order, as long as lists, grid dimensions and tile size are specified before regions. <br>


### Other Pattern Config Concepts


**Tile Coordinates** are coordinates, used to determine what section of the atlas to cut out (it dictates just the top right corner, the size if dictated by tile size specific to a region, or defaults to a global tile size.)<br>
When a single integer (index) is specifed as a tile coordinate, the final coordinate is determined using formula:
> x = index % grid_dimensions.x <br>
> y = index // grid_dimensions.x

**Tile Coordinate Ranges** are 

**Variation** is something used to distinguish tiles within the same region from each other. By default, it's a number sequence starting from 0, and going up by 1 for every next tile.<br>
This can be changed by using either a "start index", then it will start from that index and not 0.<br>
Or, by using a list, then it will go through each value in the list first, and if it runs out, it adds a number at the end (of increments it if the number was already added) and goes through the list all over again.<br>
Also if you specify several lists (which is called **List Stacking** in here), it uses the value from all of them at once, going through first list, then when it's done, it wraps back around and gets to the next value of the second list, and the cycle repeats.<br>
Think of counting, you go from 0 to 9, and then set the digit to 0 again, and increment the next one, so you get 10. Same thing here, basically. Except each "digit" at each place is a value in each list.<br>
Examples:<br>
There is list M which contains A, B<br>
And a list N which contains C, D<br>
When just list M is used, it produces sequence:<br>
>0 -> A<br>
 1 -> B<br>
 2 -> A1<br>
 3 -> B1<br>
 4 -> A2<br>
 5 -> B3<br>
...<br>

Which is while kinda cursed, it has it's reasons.

When both lists are used together, they produce:<br>
>0 -> AC<br>
 1 -> BC<br>
 2 -> AD<br>
 3 -> BD<br>
 4 -> AC1<br>
 5 -> BC1<br>
 ...

Does look a bit weird, having no digits and then a 1 all of a sudden, but it's easier to see when something went wrong this way, and easier to tell what exactly.<br>

### Region Flags

- `--append` (alias: `-a`)<br>
  Makes the tiles not overwrite already existing files, when cutting an atlas.
<br> <br>
- `--no_numbers` (alias: `-nn`)
  Removes the numbers from the tile name variation, mostly useful when cutting out single tiles per region.
- `--list` `[optional] <name>` (alias: `-l`)<br>
  Adds a list of the said name to be part of the tile name variation.<br>
  If name is not specified, it defaults to `null`.
- `--fancy_insert` (alias: `-fi`)<br>
  Used to insert variation in places of `%` in the base name instead of just appending it to the end.<br>
  Alternatively, if format like `<%0>stuff<%1>` or `stuff<%1><%0>` or `<%1><%2><%0>stuff` and anything like that is detected, instead, variation from lists is inserted instead of `<%0>` for the 0th added list, 1th list instead of `<%1>`, etc.
<br> <br>
- `--vertical` (alias: `-v`)<br>
  Makes Tile Coordinate Ranges walk through the atlas vertically first, before going to the next collumn.
- `--restricted` (alias: `-r`)<br>
  Restricts Tile Coordinate Ranges from generating coordinates outside the boundaries of the start and end positions, making them generate coordinates in a rectange between them.



## Examples
Lets go over some examples to (hopefully) make the concepts explained earlier clearer.

Here is an an example atlas ([textures/example.png](textures/example.png)), that we will be using in our little tests to see how to work with Inquilt:
<br>

<img alt="example_highres" src="https://github.com/user-attachments/assets/64428520-355d-4f2f-ba8c-78830588619c" />
<br>
As you may see, it's a 4x4 atlas of 32x32 tiles, each is numbered and containing it's X (red) and Y (cyan-ish green) coordinates (everything starts from 0 as you may be able to tell).
<br><br>


Lets say, we want to cut out only the tile 5, as a first, very simple example.<br>
Lets try to write the cut pattern config for that: <br>
First, lets specify the texture

    texture: textures/example.png

As you may remember, the paths are relative to the root folder of the script, so that's the path we specified. You, however, may use any other png image on your pc by specifing the full path.

Next, as the default assumed tile size is 16, we need to specify that in our case it's 32x32:

    texture: textures/example.png
    tile_size: 32x32

Next, we have 4x4 tiles in our grid, which is actually the default assumed so we can just skip adding ` grid_dimensions `.

When we have our grid dimensions and tile size all set up, we can go and make a region, which we shall name `"example_tile"` because we can and why not, and have it select tile 5 `(1;1)`:

    texture: textures/example.png
    tile_size: 32x32

    regions: {
        example_tile [(1;1)]
    }

Alternatively, we can just write straight up an index and it will work exactly the same:

    texture: textures/example.png
    tile_size: 32x32

    regions: {
        example_tile [5]
    }

The index is just an alias to the coordinate, and will be converted into it at "compile" time.

And, to finish it up, we will add the export directory:

    texture: textures/example.png
    tile_size: 32x32

    regions: {
        example_tile [(1;1)]
    }

    export: textures/example_sliced/

Aaand it's done! possibly the most basic Cut pattern config is done, lets test it out:<br>
first, lets create a new file in the cut_configurations (`cut_configurations`) folder, paste in the contents above. Lets name it, say, `example_config.cut` for guessable reasons _(And remember that the `.cut` file extension is essential for the script to recognise it)_. And now we could run the script (`main.py`) <br>
Then, when we the script is running, lets try and see if our config is even visible or not using

    > ls

Which as you may or not remember, will show all of the pattern configs, both cut and sew.

resutlt: \<paste in the result before you release it u lazy idot\>

Great! it's visible.
Now, lets try to use that config, using:

    cut example_config

You should see it saying that everything ran correctly and the specified texture within the pattern config was successfuly cut.<br>
Lets look at the result:

This is what got selected by the script, just like we asked it to:<br>
<img alt="example_highres.5_selected" src="https://github.com/user-attachments/assets/8b2589d8-4102-4851-a46b-d512175b0a8d" /><br>
(which I marked as still bright, and the rest is dulled down; this is obviously done just for the visualization purposes)

And the result tile<br>
<img alt="example_highres.5_cut_out" src="https://github.com/user-attachments/assets/eec236f5-3b1a-4c1d-a3f7-203bcac10232" /><br>
Was saved as `textures/example_sliced/example_tile0.png`, just as we specified!<br>
As you may also notice it has "0" at the end of it's filename.<br>
It's because this script was designed with the aim to cut out textures in bulk, so it by default numbers all of them, even if they are just single tiles.<br>
We could either fix this by throwing in a `--no_numbers` flag (or just `-nn` for short)

    texture: textures/example.png
    tile_size: 32x32

    regions: {
        example_tile --no_numbers [(1;1)]
    }

    export: textures/example_sliced/

That will work just fine, and will get rid of the number. <br>
But, while that often is very useful, that's also boring. <br>
So, lets make it cut out several tiles at a time instead!
Lets say, we now want to cut out tiles from 5 `(1;1)` all the way up to 10 `(2;2)`<br>
What we can do is this:

    texture: textures/example.png
    tile_size: 32x32

    regions: {
        example_tile [(1;1), (1;2), (1;3), (2;0), (2;1), (2;2)]
    }

    export: textures/example_sliced/

While it will work, it's also very is naive and silly, and there is a much better way using _coordinate ranges_. Basically, you specify the starting coordinate (in this case, `(1;1)`), and the ending coordinate (in this case, `(2;2)`), separated by a dash (`-`)<br>
So: <br>

    texture: textures/example.png
    tile_size: 32x32

    regions: {
        example_tile [(1;1)-(2;2)]
    }

    export: textures/example_sliced/

It will work _exactly_ the same, but it is now shorter!

Lets test it out, by using all the same command as before:

    cut example_config

Now, this is what got selected by the script, again, just like we asked it to:<br>
<img alt="example_highres.5_to_10_selected" src="https://github.com/user-attachments/assets/10cd1e35-30e9-4817-85f8-2fc35f95fa99" /><br>

And the result tiles are<br>
<img alt="example_highres.5_cut_out" src="https://github.com/user-attachments/assets/eec236f5-3b1a-4c1d-a3f7-203bcac10232" />
<img alt="example_highres.6_cut_out" src="https://github.com/user-attachments/assets/3e5a9600-b443-434d-99b4-79b5c389e72e" />
<img alt="example_highres.7_cut_out" src="https://github.com/user-attachments/assets/5861b35c-891c-4c3f-8885-5978bfb2c2d0" />
<img alt="example_highres.8_cut_out" src="https://github.com/user-attachments/assets/b1a2a9ef-0346-41a0-9d15-549584c9aff5" />
<img alt="example_highres.9_cut_out" src="https://github.com/user-attachments/assets/47be3cbc-f0b5-456d-9431-39019ac2777c" />
<img alt="example_highres.10_cut_out" src="https://github.com/user-attachments/assets/c1e59046-bd76-49f7-8a6d-a95d248ae470" />
<br>
which are named as `example_tile0`, `example_tile1`, `example_tile2`, `example_tile3`, `example_tile4`, `example_tile5`, respectfully. <br>
Again, since the numbering starts at 0.

But what if that's not how we wanted to select the tiles from 5 to 10? What if, we wanted to select it _restricted_ within the boundries of the start and end, forming a rectange?<br>
Because this is exactly what the `--restricted` flag is for (or just `-r` for short).

Lets try it:

    texture: textures/example.png
    tile_size: 32x32

    regions: {
        example_tile --restricted [(1;1)-(2;2)]
    }

    export: textures/example_sliced/

And this is what got selected now after we used it: <br>
<img src="for_readme/example_highres.5_to_10_selected_restricted.png"><br>

And the result tiles are now just<br>
<img alt="example_highres.5_cut_out" src="https://github.com/user-attachments/assets/eec236f5-3b1a-4c1d-a3f7-203bcac10232" />
<img alt="example_highres.6_cut_out" src="https://github.com/user-attachments/assets/3e5a9600-b443-434d-99b4-79b5c389e72e" />
<img alt="example_highres.9_cut_out" src="https://github.com/user-attachments/assets/47be3cbc-f0b5-456d-9431-39019ac2777c" />
<img alt="example_highres.10_cut_out" src="https://github.com/user-attachments/assets/c1e59046-bd76-49f7-8a6d-a95d248ae470" />
<br>

For our convenience reasons, lets number the tiles in the top right corner in blue on an atlas to see the order better, you will later see why it will be so useful:<br>
<img alt="example_highres.5_to_10_selected_restricted_horizontal_blue_numbered" src="https://github.com/user-attachments/assets/879fc329-a1a0-4544-8e2d-593ec568e51c" />><br>


Hmmm, but what if we want, for example, select tiles from 5 to 10 without being restricted to a box, and go not through the whole row first, before moving onto the next one (like we were doing before), but rather go through the whole collumn and go to the next one? Basically walk through the tiles _vertically_, not horizontally.<br>
For this case, we have a `--vertical` flag (or just `-v` for short):<br>
// ALT: (pls help decide or just make it better idk)<br>
Hmmm, but what if we want to first go down through the whole collumn, before going onto the next one (and not through a whole row, before going onto the next one, unlike what we were doing before), AKA walk _vertically_, not horizontally?<br>
For this case, we have a `--vertical` flag (or just `-v` for short):<br>

    texture: textures/example.png
    tile_size: 32x32

    regions: {
        example_tile --vertical [(1;1)-(2;2)]
    }

    export: textures/example_sliced/

And now, as ou may see, this is what got selected now:<br>
<img alt="example_highres.5_to_10_selected_vertical_blue_numbered" src="https://github.com/user-attachments/assets/6d41775d-d19d-47ac-8164-58535974df86" /><br>

Okay, and now lets try to _combine_ both vertical and restricted modes together for fun, and use the short forms of flags:

    texture: textures/example.png
    tile_size: 32x32

    regions: {
        example_tile -v -r [(1;1)-(2;2)]
    }

    export: textures/example_sliced/

Which results into:<br>
<img alt="example_highres.5_to_10_selected_restricted_vertical_blue_numbered" src="https://github.com/user-attachments/assets/73182786-ef24-413a-9836-facc30078f74" /><br>

I am skipping over what the result tiles look like and their names as you probably may guess it yourself by now _(unless you just randomly decided to jump at this exact like without reading any of the other examples)_

Hmmm, but can we have several coordinate ranges within a single region?<br>
Of course we can!

    texture: textures/example.png
    tile_size: 32x32

    regions: {
        example_tile [0-3, 8-11]
    }

    export: textures/example_sliced/

And, yet again, when we slice the atlas using our config we get this:<br>
<img alt="example_highres.0_to_3_and_8_to_11_selected_blue_numbered" src="https://github.com/user-attachments/assets/0df1d0f6-10f2-4dca-9c86-d72194250d02" /><br>

But, what if you want to, for example, slice everything until a certain tile, without having to specify a certain start? Just, everything there is until, lets say, tile 7.<br>
Or, even more usefully, everything from tile 8, up to the last tile? without having to explicitly the end...<br>
Or, better yet, just slice the whole atlas completely! Without even thinking about any coordinates, just say to cut the whole.<br>
For that, you can mitigate either a start, or end, or _both_ coordinates of a range.

For the first case (cutting everything up until tile 7), we can do this: <br>

    texture: textures/example.png
    tile_size: 32x32

    regions: {
        example_tile [-(3;1)]
    }

    export: textures/example_sliced/

Result:<br>
<img alt="example_highres.start_to_7_selected_blue_numbered" src="https://github.com/user-attachments/assets/eeb7d60d-3777-47a3-9029-fe1655d6eb27" /><br>

For the second (cutting everything to the end, starting from tile 8), this: <br>

    texture: textures/example.png
    tile_size: 32x32

    regions: {
        example_tile [(0;2)-]
    }

    export: textures/example_sliced/

Result:<br>
<img alt="example_highres.8_to_end_selected_blue_numbered" src="https://github.com/user-attachments/assets/d1b240b1-4096-43b6-b661-8b9dd280a398" /><br>

And for the last, for just cutting it completely, it's just that:

    texture: textures/example.png
    tile_size: 32x32

    regions: {
        example_tile [-]
    }

    export: textures/example_sliced/

Result:<br>
<img alt="example_highres.start_to_end_selected_blue_numbered" src="https://github.com/user-attachments/assets/432ff589-86e2-4ccf-9924-784a9d848e14" /><br>


If I'm completely honest I am getting tired of making these examples.<br>
Anyways, great! You now know how to slice a primitive atlas!<br>
But, what if you have differently sized tiles on the same exact atlas?

What if, for example, you had this:<br>
<img alt="second_example_highres" src="https://github.com/user-attachments/assets/e428e87f-053e-45ab-a2e1-a1202f25ce4f" />><br>

As you may see, we have the 32x32 tiles, some 64x32 ones, as well as 32x64 ones, and even a single, big and juicy, 64x64 tile.<br>
To deal with that, we can use multiple regions with differently sized tiles:

    texture: textures/second_example.png
    tile_size: 32x32

    regions: {
        example_tile -r [0-5]
        example_tile 32x64 [2-3]
        example_tile 64x32 -v [8-12]
        example_tile 64x64 -v [10]
    }

    export: textures/second_example_sliced/

Notice how we specified the coordinates of the top left corner, since that is the "anchor" of a tile if you want to call this way, and from there tiles expand according to their size.<br>
Also, again, the `tile_size` variable is used to calculate final coordinates for _all_ tiles regardless of the tile size of a region, the tile size of a region is only used to know how big of an area to cut out.

So lets try and look at our perfectly and flawlessly cut out tiles:<br>
<img alt="second_example_highres.8_cut_out" src="https://github.com/user-attachments/assets/22ab39b3-8de6-47cb-a505-a998014d9f60" /><br>
<img alt="second_example_highres.7_cut_out" src="https://github.com/user-attachments/assets/be42e022-1a26-4cfa-9156-6f8990242fd6" /><br>
<img alt="second_example_highres.2_cut_out" src="https://github.com/user-attachments/assets/700cdccc-8c29-45e0-8e20-e1d71ac2907a" />
<img alt="second_example_highres.3_cut_out" src="https://github.com/user-attachments/assets/6a15e3fa-1aaa-425e-9897-b890d85a692e" />
<br>

...Wait a second-<br>
This... is not we wanted.<br>
We wanted to cut out tiles from coordinates `(0;0)` to `(1;1)` in a box (restricted mode), then we wanted to cut tiles from `(2;0)` to `(3;0)`, and then `(0;2)` to `(0;3)`, and the single `(3;3)` one (indeces are just aliases for those coordinates as you may remember)<br>
So 4+2+2+1 = 9 tiles total, not 4? What happened?<br>
You see, each region starts from 0 regardless of the name, and thus, we have first cut out the first 4 tiles and named them from 0 to 3, then cut out the second region and named the tiles from 0 to 1 (overwriting the previous ones), then did the same exact thing for the third one, and finally got the big tile just named ending with 0, overwriting the 0th one again...<br>
So we got the first tile as the only one from the fourth region, the second one like the second one from the third region, and third and fourth from the first region. They have just overwritten each other.<br>

We always can name each region differently, but what if that's not what we want? what if we just want a single sequence of tiles, named from 0 to 8?
For that, there is always a "start index" property of a region, a single integer number going right after the coordinates selection, like this:

    texture: textures/second_example.png
    tile_size: 32x32

    regions: {
        example_tile -r [0-5]
        example_tile 32x64 [2-3] 4
        example_tile 64x32 -v [8-12] 6
        example_tile 64x64 -v [10] 8
    }

    export: textures/second_example_sliced/

And, lets look at the results:<br>
<img alt="second_example_highres.0_cut_out" src="https://github.com/user-attachments/assets/c770e1ec-c745-4dc8-acf2-30f8832d8dfa" />
<img alt="second_example_highres.1_cut_out" src="https://github.com/user-attachments/assets/4696ca02-1a59-4b6d-8fb3-f5d11fc14104" />
<img alt="second_example_highres.2_cut_out" src="https://github.com/user-attachments/assets/700cdccc-8c29-45e0-8e20-e1d71ac2907a" />
<img alt="second_example_highres.3_cut_out" src="https://github.com/user-attachments/assets/6a15e3fa-1aaa-425e-9897-b890d85a692e" /><br>
<img alt="second_example_highres.4_cut_out" src="https://github.com/user-attachments/assets/fa8bc3ec-1dbd-4094-a6a1-cc3f3c83a3e7" />
<img alt="second_example_highres.5_cut_out" src="https://github.com/user-attachments/assets/c78ece2f-bfd6-4d24-a1bc-616d59fa665f" /><br>
<img alt="second_example_highres.6_cut_out" src="https://github.com/user-attachments/assets/d598a17e-69f3-41d4-b11f-a48c3a846c63" />
<img alt="second_example_highres.7_cut_out" src="https://github.com/user-attachments/assets/be42e022-1a26-4cfa-9156-6f8990242fd6" /><br>
<img alt="second_example_highres.8_cut_out" src="https://github.com/user-attachments/assets/22ab39b3-8de6-47cb-a505-a998014d9f60" />

<br>

Perfect! that's what we wanted!

Hmmm... What if, though, we don't want to name the tiles as numbers? What if, we have a sheet of, for example, different item textures?<br>
Can we just slice it all, without having to specify each region individually and adding a `--no_numbers` flag?<br>
YES! Yes we can >:3<br>

For that purpose (and many other purposes) a feature called Lists exists.
Basically, you define a list of names, and then use it in a region using a `--list` flag (or `-l` for short)

Lets imagine we have an atlas like this:<br>
<img alt="apples_highres" src="https://github.com/user-attachments/assets/94d425cb-f038-44a3-a0a2-0bbf9b7e4a4b" /><br>
An 4x1 atlas filled with different kinds of apples.<br>

Lets say, we have a regular apple, a small apple, a big one, and a squished one.
Then, what we can do, is define a list of their types, like this: <br>

    list apple_types: [
        regular,
        small,
        big,
        squished
    ]

_(Notice the colon after the name, I keep forgetting it personally)_

And write the rest of the config:

    texture: textures/apples.png

    grid_dimensions: 4x1
    // no tile_size needed, as the default is already 16x16

    list apple_shapes: [
        regular,
        small,
        big,
        squished
    ]

    regions: {
        apple_ --list apple_shapes [-]
    }

    export: textures/apple_slices/

Which produces these tiles, named `apple_regular`, `apple_small`, `apple_big` and `apple_squished` accordingly:<br>
<img alt="apple_regular" src="https://github.com/user-attachments/assets/ba4b5000-dfdd-46c9-87fd-5ba6ea9b9b4a" /> <img alt="separator" src="https://github.com/user-attachments/assets/ab58baa4-03ce-4f4d-9e96-600f24d6129f" />
<img alt="apple_small" src="https://github.com/user-attachments/assets/9e49d2a1-4501-4707-8aac-927c2e309c0a" /> <img alt="separator" src="https://github.com/user-attachments/assets/ab58baa4-03ce-4f4d-9e96-600f24d6129f" />
<img alt="apple_big" src="https://github.com/user-attachments/assets/50030675-dc13-47dc-907d-0bfd5d013f46" /> <img alt="separator" src="https://github.com/user-attachments/assets/ab58baa4-03ce-4f4d-9e96-600f24d6129f" />
<img alt="apple_squished" src="https://github.com/user-attachments/assets/f71ee035-dc36-43c3-a830-6d171f47e95e" /><br>
<br>
(Using the separator bars just so it's easier to see separate tiles)

Now, lets go 1 step up, and have both apples _and_ pears, in the same atlas, and use the same list for variation for them.

The atlas looks like this:<br>
<img alt="fruits_highres" src="https://github.com/user-attachments/assets/c25abcbd-0dd2-4199-a326-7e03c04da228" /><br>

And the config looks like this:<br>

    texture: textures/apples.png

    grid_dimensions: 4x2

    list fruit_shapes: [
        regular,
        small,
        big,
        squished
    ]

    regions: {
        apple_ --list fruit_shapes [(0;0)-(3;0)]
        pear_  --list fruit_shapes [(0;1)-(3;1)]
    }

    export: textures/fruit_slices/

Which resulted into these tiles:<br>
<img alt="apple_regular" src="https://github.com/user-attachments/assets/ba4b5000-dfdd-46c9-87fd-5ba6ea9b9b4a" /> <img alt="separator" src="https://github.com/user-attachments/assets/ab58baa4-03ce-4f4d-9e96-600f24d6129f" />
<img alt="apple_small" src="https://github.com/user-attachments/assets/9e49d2a1-4501-4707-8aac-927c2e309c0a" /> <img alt="separator" src="https://github.com/user-attachments/assets/ab58baa4-03ce-4f4d-9e96-600f24d6129f" />
<img alt="apple_big" src="https://github.com/user-attachments/assets/50030675-dc13-47dc-907d-0bfd5d013f46" /> <img alt="separator" src="https://github.com/user-attachments/assets/ab58baa4-03ce-4f4d-9e96-600f24d6129f" />
<img alt="apple_squished" src="https://github.com/user-attachments/assets/f71ee035-dc36-43c3-a830-6d171f47e95e" /><br>
<br>
<img alt="pear_regular" src="https://github.com/user-attachments/assets/4885f439-6361-4257-aab8-1049f5fd362e" /> <img alt="separator" src="https://github.com/user-attachments/assets/ab58baa4-03ce-4f4d-9e96-600f24d6129f" />
<img alt="pear_small" src="https://github.com/user-attachments/assets/ce4eeb28-18a4-49e6-8a6e-498bdb20b609" /> <img alt="separator" src="https://github.com/user-attachments/assets/ab58baa4-03ce-4f4d-9e96-600f24d6129f" />
<img alt="pear_big" src="https://github.com/user-attachments/assets/e44d273c-a500-48cf-b3ec-ea0e806c89b2" /> <img alt="separator" src="https://github.com/user-attachments/assets/ab58baa4-03ce-4f4d-9e96-600f24d6129f" />
<img alt="pear_squished" src="https://github.com/user-attachments/assets/6da56221-9dd2-4c31-9dfd-29f2d16d1277" /><br>
<br>

Hmmm...
Does `apple_regular`, `pear_small`, etc even sound good?
Honestly it does in the context of code and probably is better, but lets pretend for a second we want a more human-like names like `regular_apple` or `small_pear`, etc, can we do it?<br>
For that, we need to _insert_ the variation, not append it at the end of the name, which is the purpose of the `--fancy_insert` flag (`-fi` for short)<br>
It makes the variation to replace the `%` symbols in the base name, which can be used like this:

    texture: textures/fruits.png

    grid_dimensions: 4x2

    list fruit_shapes: [
        regular,
        small,
        big,
        squished
    ]

    regions: {
        %_apple -l fruit_shapes --fancy_insert [(0;0)-(3;0)]
        %_pear  -l fruit_shapes --fancy_insert [(0;1)-(3;1)]
    }

    export: textures/fruit_slices/

And, when run, it gave us names `regular_apple`, `small_apple`, `big_apple`, `squished_apple`, `regular_pear`, `small_pear`, `big_pear`, `squished_pear`, which is what we wanted :3<br>


Great!<br>
But, what if, we wanted to _somehow_ cut out both with a single region?<br>
Is there is even a way?<br>
Well, yes, there is!

The method we can use is called list stacking, basically you assign several lists to the same region, and it sort of goes through every possible combination of their values in order.<br>
Which may sound confusing to some, so we better try it to see how it works:

    texture: textures/fruits.png

    grid_dimensions: 4x2

    list fruit_shapes: [
        regular,
        small,
        big,
        squished
    ]

    list fruits: [
        _apple,
        _pear
    ]

    regions: {
        _ --list fruit_shapes --list fruits [-]
    }

    export: textures/fruit_slices/

The combined `--list fruit_shapes` and `--list fruits` would produce variation seqence:
> regular_apple<br>
  small_apple<br>
  big_apple<br>
  squished_apple<br>
  regular_pear<br>
  small_pear<br>
  big_pear<br>
  squished_pear<br>

(Note how we used `_` as a name, since a single underscore is interpreted as "blank", aka empty string)<br>

The resulting tiles look like, this, just like before:<br>
<img alt="apple_regular" src="https://github.com/user-attachments/assets/ba4b5000-dfdd-46c9-87fd-5ba6ea9b9b4a" /> <img alt="separator" src="https://github.com/user-attachments/assets/ab58baa4-03ce-4f4d-9e96-600f24d6129f" />
<img alt="apple_small" src="https://github.com/user-attachments/assets/9e49d2a1-4501-4707-8aac-927c2e309c0a" /> <img alt="separator" src="https://github.com/user-attachments/assets/ab58baa4-03ce-4f4d-9e96-600f24d6129f" />
<img alt="apple_big" src="https://github.com/user-attachments/assets/50030675-dc13-47dc-907d-0bfd5d013f46" /> <img alt="separator" src="https://github.com/user-attachments/assets/ab58baa4-03ce-4f4d-9e96-600f24d6129f" />
<img alt="apple_squished" src="https://github.com/user-attachments/assets/f71ee035-dc36-43c3-a830-6d171f47e95e" /> <br>
<br>
<img alt="pear_regular" src="https://github.com/user-attachments/assets/4885f439-6361-4257-aab8-1049f5fd362e" /> <img alt="separator" src="https://github.com/user-attachments/assets/ab58baa4-03ce-4f4d-9e96-600f24d6129f" />
<img alt="pear_small" src="https://github.com/user-attachments/assets/ce4eeb28-18a4-49e6-8a6e-498bdb20b609" /> <img alt="separator" src="https://github.com/user-attachments/assets/ab58baa4-03ce-4f4d-9e96-600f24d6129f" />
<img alt="pear_big" src="https://github.com/user-attachments/assets/e44d273c-a500-48cf-b3ec-ea0e806c89b2" /> <img alt="separator" src="https://github.com/user-attachments/assets/ab58baa4-03ce-4f4d-9e96-600f24d6129f" />
<img alt="pear_squished" src="https://github.com/user-attachments/assets/6da56221-9dd2-4c31-9dfd-29f2d16d1277" /><br>
<br>

This is technically excessive for this simple case, and I might rather slightly prefer the previous method when amount of secondary variation is lower then 3 or 4, but if you, for example, have an atlas of block textures, 30 materials 20 patterns each, such thing may become a livesaver... not literally, but you get what I mean.

But, what if we want the `apple_regular`, `pear_small`, etc naming scheme again, since that's what we prefer in some cases?

You may do this instead:

    texture: textures/fruits.png

    grid_dimensions: 4x2

    list fruit_shapes: [
        regular,
        small,
        big,
        squished
    ]

    list fruits: [
        apple_,
        pear_
    ]

    regions: {
        _ --list fruits --list fruit_shapes -v [-]
    }

    export: textures/fruit_slices/

And now, the combined `--list fruits` and `--list fruit_shapes`_(notice the order change)_ would produce variation seqence:
> apple_regular<br>
  pear_regular<br>
  apple_small<br>
  pear_small<br>
  apple_big<br>
  pear_big<br>
  apple_squished<br>
  pear_squished<br>

Notice the usage of `-v` flag, to make the selection order match the sequence generated by our coordinate range.

Hmm... but do we really need that `-v` flag? and these underscores in `apple_` and `pear_`?<br>
May we get away with just using regular horizontal range, and lists that do not contain redundant underscores at the end of all of it's elements? Is there a better way?<br>
As you may have probably guessed by now from how I worded this, yes, there is!

You see, when trying to do a fancy insert, it tries to look for `<%0>`, `<%1>`, `<%2>`, `<%3>`, etc type things first (in that order), and fill those in with individual values from each list, and only if it cannot find anything lie this in the base name it resorts to just replacing `%` with the whole variation just sticked together.

So, we just need to use format like `<%1>_<%0>` for our base name, so we get the benefits of order from `--list fruit_shapes` & `--list fruits`, and won't need the redundant underscores at the and of out fruit types (from the `fruits` list), that's cool!

So, lets actually apply it:

    texture: textures/fruits.png

    grid_dimensions: 4x2

    list fruit_shapes: [
        regular,
        small,
        big,
        squished
    ]

    list fruits: [
        apple,
        pear
    ]

    regions: {
        // reminder that -fi is short for --fancy_insert
        <%1>_<%0> -fi --list fruit_shapes --list fruits [-]
    }

    export: textures/fruit_slices/

Aaand, if we test it, it works exactly as we wanted!


But...<br>
What if, we don't want to cut anything just yet, and rather sew existing textures, modify them all at once, and then cut back down?<br>
So far we were only ever talking about cutting atlases, but new sewing them together, which is actually not that different!<br>
The format is almost exactly the same, with a few key differences:
- The Sew pattern configs have a `base_directory` field to grab textures out of, but don't have the `texture` field like the cut configs do, for obvious reasons.
- The tile size in regions is ignored, and instead the actual texture size is used.
- Is almost the same thing but raised to power negative 1

So, lets try as a little example try to stitch our just freshly cut textures back into an atlas, but maybe swap apples and pears places, and later look at actually practical applications of sewing.

So, first, change the `texture` to `base_directory`, and have it be the same as our `export` directory, so we use the exact same textures we have just cut out:

    base_directory: textures/fruit_slices/

Then, lets add the rest of the body of the script, except the `export` field, as it will have to be different:

    base_directory: textures/fruit_slices/

    grid_dimensions: 4x2

    list fruit_shapes: [
        regular,
        small,
        big,
        squished
    ]

    list fruits: [
        apple,
        pear
    ]

    regions: {
        <%1>_<%0> -fi -l fruit_shapes -l fruits [-]
    }

And finally, lets say we want to save this texture as `textures/fruits_resewn_back.png`, so that's what we will set out `export` field to:

    base_directory: textures/fruit_slices/

    grid_dimensions: 4x2

    list fruit_shapes: [
        regular,
        small,
        big,
        squished
    ]

    list fruits: [
        apple,
        pear
    ]

    regions: {
        <%1>_<%0> -fi -l fruit_shapes -l fruits [-]
    }

    export: textures/fruits_resewn_back.png

Save it as something like `sew_configurations/stitching_the_fruit_slices_back.sew`, Aaand we're done!<br>
Yes, it's that easy!

It will try to grab textures like `regular_apple`, `small_pear`, etc out of the `textures/fruit_slices/` folder, and place it at the positions in the exact same manner as the cut config tries to cut the tiles out!

Oh wait, we wanted to swap the apples and pears! Which is very easy in this case, as we literally just need to swap the `apple` and `pear` together in the `fruits` list:

    base_directory: textures/fruit_slices/

    grid_dimensions: 4x2

    list fruit_shapes: [
        regular,
        small,
        big,
        squished
    ]

    list fruits: [
        pear,
        apple
    ]

    regions: {
        <%1>_<%0> -fi -l fruit_shapes -l fruits [-]
    }

    export: textures/fruits_resewn_back.png

And now, lets try it, using the

    > sew stitching_the_fruit_slices_back

command, which produced the following atlas:<br>
<img alt="fruits_highres.resewn_back" src="https://github.com/user-attachments/assets/a2d9c181-3556-41fe-b958-49904a2fb8e2" /><br>

Neat! it works!

But, lets now imagine we want 


I am going to murder somebody rn
moving all of the sh\*t on a "github wiki"
the idea is super cool, but how you add content is f\*cking atrocious in every way.
fire whoever the actual hell came up with it.

# ⚠ DEPENDENCIES!!!
**It won't run right out of the box, as you need to install `pillow` module for Python (and obviously Python itself (NOT 3.14 or later, it doesn't work on it, it was tested and written on 3.13.0 so this is the recommended Python version))**<br>
Make sure you have both (download python on the [offical site](https://www.python.org/downloads/release/python-3130/)), and have `pillow`//(insert a link to it) installed using a `pip install pillow` command in the terminal/cmd/console/however you wish to call it.




## What made me make this tool?
Basically, I am a person that likes ✨*variation*✨, so natually I was making alot of textures. But, here is the problem, modifing each texture individually is a MASSIVE pain and a MASSIVE slowdown, and if you don't like how it looks in-game, making adjustments _to- every- single- texture-... was NOT pleasant to say the least..._<br>

So, the solution was pretty easy: just draw everything in atlases! you could see how each texture looks relative to one another, easy modification and creation of all of them in bulk, but, there was still a problem... as minecraft expects individual textures and not atlases, you can't just throw in an atlas and expect minecraft to slice it somehow.<br>
(I mean- _technically you sort of kind of can if you mess with modeles, but that's very annoying to do._)<br>

To fix this issue, you need to slice the entire atlas back into the individual textures... which takes alot of time aswell, and if you realised that you didn't like how it looked in-game, _you need to do all of this all over again._<br>
Which is very draining and not fun at all!<br>

So, what I did is that I made a script that will do the slicing and stitching parts for me completely automatically, so I can focus on the fun stuff and not the draining time-consuming stuff!<br>
<br>

#### **TL;DR**: me want not horrid bulk texture modification.











<img width="128" height="128" alt="apple_big" src="https://github.com/user-attachments/assets/50030675-dc13-47dc-907d-0bfd5d013f46" />
<img width="128" height="128" alt="apple_regular" src="https://github.com/user-attachments/assets/ba4b5000-dfdd-46c9-87fd-5ba6ea9b9b4a" />
<img width="128" height="128" alt="apple_small" src="https://github.com/user-attachments/assets/9e49d2a1-4501-4707-8aac-927c2e309c0a" />
<img width="128" height="128" alt="apple_squished" src="https://github.com/user-attachments/assets/f71ee035-dc36-43c3-a830-6d171f47e95e" />
<img width="512" height="128" alt="apples_highres" src="https://github.com/user-attachments/assets/94d425cb-f038-44a3-a0a2-0bbf9b7e4a4b" />
<img width="128" height="128" alt="example_highres 0_cut_out" src="https://github.com/user-attachments/assets/25187723-04a5-4436-836c-8374ade71ce8" />
<img width="128" height="128" alt="example_highres 1_cut_out" src="https://github.com/user-attachments/assets/7d7ac4d8-ef25-4c03-ad3f-fab8fd3444c3" />
<img width="128" height="128" alt="example_highres 2_cut_out" src="https://github.com/user-attachments/assets/bfde8b97-b1d9-45cd-87fd-2ca95d422255" />
<img width="128" height="128" alt="example_highres 3_cut_out" src="https://github.com/user-attachments/assets/b0c71a6a-cdc8-43c1-a8d7-c2bbbfa0b978" />
<img width="128" height="128" alt="example_highres 4_cut_out" src="https://github.com/user-attachments/assets/a2c05afe-dfad-41fe-8ced-8beeed60aa23" />
<img width="128" height="128" alt="example_highres 5_cut_out" src="https://github.com/user-attachments/assets/eec236f5-3b1a-4c1d-a3f7-203bcac10232" />
<img width="512" height="512" alt="example_highres 5_selected" src="https://github.com/user-attachments/assets/8b2589d8-4102-4851-a46b-d512175b0a8d" />
<img width="512" height="512" alt="example_highres 5_to_10_selected" src="https://github.com/user-attachments/assets/10cd1e35-30e9-4817-85f8-2fc35f95fa99" />
<img width="512" height="512" alt="example_highres 5_to_10_selected_restricted" src="https://github.com/user-attachments/assets/afe8cdc1-f26b-49bd-8e2a-6d0a6f7c0b43" />
<img width="512" height="512" alt="example_highres 5_to_10_selected_restricted_horizontal_blue_numbered" src="https://github.com/user-attachments/assets/879fc329-a1a0-4544-8e2d-593ec568e51c" />
<img width="512" height="512" alt="example_highres 5_to_10_selected_restricted_vertical_blue_numbered" src="https://github.com/user-attachments/assets/73182786-ef24-413a-9836-facc30078f74" />
<img width="512" height="512" alt="example_highres 5_to_10_selected_vertical_blue_numbered" src="https://github.com/user-attachments/assets/6d41775d-d19d-47ac-8164-58535974df86" />
<img width="128" height="128" alt="example_highres 6_cut_out" src="https://github.com/user-attachments/assets/3e5a9600-b443-434d-99b4-79b5c389e72e" />
<img width="128" height="128" alt="example_highres 7_cut_out" src="https://github.com/user-attachments/assets/5861b35c-891c-4c3f-8885-5978bfb2c2d0" />
<img width="128" height="128" alt="example_highres 8_cut_out" src="https://github.com/user-attachments/assets/b1a2a9ef-0346-41a0-9d15-549584c9aff5" />
<img width="512" height="512" alt="example_highres 8_to_end_selected_blue_numbered" src="https://github.com/user-attachments/assets/d1b240b1-4096-43b6-b661-8b9dd280a398" />
<img width="128" height="128" alt="example_highres 9_cut_out" src="https://github.com/user-attachments/assets/47be3cbc-f0b5-456d-9431-39019ac2777c" />
<img width="128" height="128" alt="example_highres 10_cut_out" src="https://github.com/user-attachments/assets/c1e59046-bd76-49f7-8a6d-a95d248ae470" />
<img width="128" height="128" alt="example_highres 11_cut_out" src="https://github.com/user-attachments/assets/36053639-826e-4c8d-b817-99297f373426" />
<img width="128" height="128" alt="example_highres 12_cut_out" src="https://github.com/user-attachments/assets/03faf334-28fb-4413-9708-9bebf0555c1e" />
<img width="128" height="128" alt="example_highres 13_cut_out" src="https://github.com/user-attachments/assets/a7354804-43e2-4705-95fc-631d1d5c368f" />
<img width="128" height="128" alt="example_highres 14_cut_out" src="https://github.com/user-attachments/assets/dad3327a-c055-4469-b662-61471cefb562" />
<img width="128" height="128" alt="example_highres 15_cut_out" src="https://github.com/user-attachments/assets/cdd95275-343a-419f-a6fd-1575d835439c" />
<img width="512" height="512" alt="example_highres" src="https://github.com/user-attachments/assets/64428520-355d-4f2f-ba8c-78830588619c" />
<img width="512" height="512" alt="example_highres start_to_end_selected_blue_numbered" src="https://github.com/user-attachments/assets/432ff589-86e2-4ccf-9924-784a9d848e14" />
<img width="512" height="256" alt="fruits_highres" src="https://github.com/user-attachments/assets/c25abcbd-0dd2-4199-a326-7e03c04da228" />
<img width="128" height="128" alt="pear_big" src="https://github.com/user-attachments/assets/e44d273c-a500-48cf-b3ec-ea0e806c89b2" />
<img width="128" height="128" alt="pear_regular" src="https://github.com/user-attachments/assets/4885f439-6361-4257-aab8-1049f5fd362e" />
<img width="128" height="128" alt="pear_small" src="https://github.com/user-attachments/assets/ce4eeb28-18a4-49e6-8a6e-498bdb20b609" />
<img width="128" height="128" alt="pear_squished" src="https://github.com/user-attachments/assets/6da56221-9dd2-4c31-9dfd-29f2d16d1277" />
<img width="128" height="128" alt="second_example_highres 0_cut_out" src="https://github.com/user-attachments/assets/c770e1ec-c745-4dc8-acf2-30f8832d8dfa" />
<img width="128" height="128" alt="second_example_highres 1_cut_out" src="https://github.com/user-attachments/assets/4696ca02-1a59-4b6d-8fb3-f5d11fc14104" />
<img width="128" height="128" alt="second_example_highres 2_cut_out" src="https://github.com/user-attachments/assets/700cdccc-8c29-45e0-8e20-e1d71ac2907a" />
<img width="128" height="128" alt="second_example_highres 3_cut_out" src="https://github.com/user-attachments/assets/6a15e3fa-1aaa-425e-9897-b890d85a692e" />
<img width="128" height="256" alt="second_example_highres 4_cut_out" src="https://github.com/user-attachments/assets/fa8bc3ec-1dbd-4094-a6a1-cc3f3c83a3e7" />
<img width="128" height="256" alt="second_example_highres 5_cut_out" src="https://github.com/user-attachments/assets/c78ece2f-bfd6-4d24-a1bc-616d59fa665f" />
<img width="256" height="128" alt="second_example_highres 6_cut_out" src="https://github.com/user-attachments/assets/d598a17e-69f3-41d4-b11f-a48c3a846c63" />
<img width="256" height="128" alt="second_example_highres 7_cut_out" src="https://github.com/user-attachments/assets/be42e022-1a26-4cfa-9156-6f8990242fd6" />
<img width="256" height="256" alt="second_example_highres 8_cut_out" src="https://github.com/user-attachments/assets/22ab39b3-8de6-47cb-a505-a998014d9f60" />
<img width="512" height="512" alt="second_example_highres" src="https://github.com/user-attachments/assets/e428e87f-053e-45ab-a2e1-a1202f25ce4f" />
<img width="8" height="128" alt="separator" src="https://github.com/user-attachments/assets/ab58baa4-03ce-4f4d-9e96-600f24d6129f" />
<img width="512" height="512" alt="example_highres start_to_7_selected_blue_numbered" src="https://github.com/user-attachments/assets/eeb7d60d-3777-47a3-9029-fe1655d6eb27" />
<img width="512" height="512" alt="example_highres 0_to_3_and_8_to_11_selected_blue_numbered" src="https://github.com/user-attachments/assets/0df1d0f6-10f2-4dca-9c86-d72194250d02" />

<img width="512" height="256" alt="fruits_highres resewn_back" src="https://github.com/user-attachments/assets/a2d9c181-3556-41fe-b958-49904a2fb8e2" />



























