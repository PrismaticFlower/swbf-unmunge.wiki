The `explode` and `assemble` modes enable studying and editing of the game's file formats without going through the munger. They are closely related and counterparts in many respects but both can be used individually. i.e you do not need to assemble a previously exploded file, it could be a completely new file you've made from scratch.

### Explode
When the `explode` mode is set the tool recursively iterate through the munged file and attempt to split up and save it into its smallest possible chunks. It has no knowledge of chunk types, as such it must guess as to if a chunk is a [Parent Chunk](Core-File-Structure#parent-chunk) or a [Data Chunk](Core-File-Structure#data-chunk).

It does this by first trying to read the chunk as if it were a parent chunk. If this causes it to read pass the end of the chunk or it notices something isn't quite right with the "children" it's reading it saves the chunk as a data chunk. Otherwise it loops over each child and performs the same process.

### Assemble
The `assemble` mode works by recursively iterating through a directory following the structure produced see [Example Directory Structure](#example-directory-structure). It will reassemble all chunks it finds back into their parents until it is left with the root ucfb chunk. The order of chunks is determined by the index component of it's name and the identifier of the chunk is determined by the identifier component of it's name. (see [Naming Scheme](#naming-scheme)) The size will be automatically calculated.

In general the important things to know are.

* The structure of the directory must match the structure produced by `explode`.
* Chunks can be added and removed arbitrarily, they will be added back in order based on their index. If two chunks have the same index behaviour is undefined. (Though unlikely to cause any real harm.)
* A chunk's identifier is determined from it's file or directory name.
* A chunk's size is determined automatically during the assembly process, in general you do not need to worry about it.
* A data chunk is saved without it's identifier or size for the reasons above.

### Naming Scheme
Bothe the explode and assemble functionality expect and follow the same naming scheme. 

If the chunk's identifier contains only alphanumeric (from Basic Latin) characters or underscores the name for it's file/directory will be.
```
<index> <identifier>
```
Otherwise if the identifier contains other, potentially problematic or just not nice looking characters it is saved as.
```
// Each byte is a byte out of identifier printed into clean alphanumeric form.
<index> <byte[0]>-<byte[1]>-<byte[2]>-<byte[3]>
```
In both cases `<index>` is the position of the chunk in it's parent. Indices do not need to be consecutive but they do determine the order of in relation to their their parent.

### Example Directory Structure
Example directory structure after explode has ran on input `foo.lvl`.

```
foo
   0 ucfb
      0 lvl_
         0 62-61-72-5f
            ...
      1 lvl_.chunk
```
