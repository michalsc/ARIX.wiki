# DOS Features

## Under the hood
Although ARIX provides most IO operations using the underlying linux kernel, it provides some features known from AmigaOS operating system, such as Volumes, Devices or Assigns. Their implementation is discussed in subsequent sections.

### Base directory layout
Once ARIX is booted it creates a tmp filesystem under the /temp/.arix mount point. This mount point does not propagate across fork/execve calls and remains fully private for the lifetime of ARIX process. Within this directory subdirectories named _.assigns_, _.volumes_ and _.devices_ are created. They will be populated by assigns of any kind, mounted volumes and available devices.

### Assigns
An Assign of name _X_ is a directory within the afore mentoned tmp filesystem, e.g. _/tmp/.arix/.assigns/X_. The contents of this directory depends solely on the type of assign:

- Regular assign - contains objects named by ordinal numbers starting from 0, each of them being a symbolic link to assigned target. 

- Late binding assign - contains single symbolic link named _target_. The first time the assign is accessed, the target will of the link will be read, evaluated and symlinked under the _0_ name. The assign will be thus converted to regular one.

- Path assign - contains single file named _path_. The file itself is a symbolic link whereas the target of the link is resolved every time the assign is accessed.

#### Example directory layout
Below an example directory layout for several assigns is shown. Here, _SYS_ is a regular assign pointing to the _System_ volume. The _UNIX_ assign is pointing to the root directory of linux. The assign _LIBS_ is pointing to two locations: directory _Libs_ on volume _System_ (primary target) and directory _Classes_ on the same volume (the first secondary target). Finally, _IMAGES_ is a _DEFER_ assign type, i.e. late binding assign. During first access the _SYS:System/Images_ path will be resolved and the assign will be converted to a regular one, probably pointing to the directory _System/Images_ of the _System_ volume. The last one, the _TEST_ is a path assign and its associated target, i.e. _USB0:data_ will be resolved every time the assign is accessed.

<pre>
/tmp/
  .arix/
    .assigns/
      SYS/
        0 -> /tmp/.arix/.volumes/System
      UNIX/
        0 -> /
      LIBS/
        0 -> /tmp/.arix/.volumes/System/Libs
        1 -> /tmp/.arix/.volumes/System/Classes
      IMAGES/
        target -> SYS:System/Images
      TEST/
        path -> USB0:data
</pre>


### Devices

### Volumes