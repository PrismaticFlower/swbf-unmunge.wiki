The file format used by the engine is not terribly dissimilar to [RIFF](https://en.wikipedia.org/wiki/Resource_Interchange_File_Format). Each file is composed of chunks, with one root chunk that is always `ucfb`.

#### Chunk Structure
| Field Name | Field Data | Description |
| ---------- | ---------- | ----------- |
| Identifier  | `byte[4]`  | Four bytes identifying the chunk. They often are ASCII/Basic Latin but do not have to be. |
| Size  | `uint32`  | The size of the chunk. Might not actually be unsigned, the game never has files big enough to matter regardless however. |
| Bytes | `byte[Size]` | The chunk's bytes. |

#### Chunk Types
There are two types of chunks, or rather two ways the game will interpret a chunk since they carry no type info aside from their identifier.

##### Parent Chunk
These chunks contain no data and only hold other chunks. (`ucfb` chunks are the most prolific example of these.) Each child will always be aligned to the four byte boundary using `nul` padding. This padding is excluded from the child's size. 

Assuming a non-zero size `Bytes[head]` (where head equals 0) can be interpreted as a child chunk. Then `head` can be advanced by `8 + Child.Size`. The `head` would then be rounded up to the nearest multiple of four and assuming it hadn't passed the end the next chunk can be read.

##### Data Chunk
A data chunk is much simpler, it's just an arbitrary array of bytes to be interpreted according to the identifier and context. 

## Name Conjecture
The format is referenced as being named "UCF" in multiple places. The most notable being the `ucfb` chunk always at the start of a file loadable by the engine. Another obvious are the `ucft` being the topmost scope in `.req` files. From this it would seem that `ucfb` stands for "UCF Binary" and `ucft` stands for `UCF Text`.

Backing up these guesses is the following error message `levelpack` will output when it loads an invalid file.
> %s is not a binary UCF file!

Furthermore each `MUNGEAPP` application has the following option.

> -TEXT (write to text format UCF file)

What is less certain is what the "UCF" stands for. However given that the format is common across all the platform the game targets two reasonable guessed would be either "Universal Container File" or "Universal Container Format". I would definitely lean towards the former, but because this all conjecture anyway I have included both.