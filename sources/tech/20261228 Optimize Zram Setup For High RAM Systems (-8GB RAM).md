[#]: subject: "Optimize Zram Setup For High RAM Systems (>8GB RAM)"
[#]: via: "https://fedoramagazine.org/optimize-zram-setup-for-high-ram-systems-8gb-ram/"
[#]: author: "Mateus Rodrigues Costa https://fedoramagazine.org/author/mateusrodcosta/"
[#]: collector: "lujun9972/lctt-scripts-1705972010"
[#]: translator: " "
[#]: reviewer: " "
[#]: publisher: " "
[#]: url: " "

Optimize Zram Setup For High RAM Systems (>8GB RAM)
======

![][1]

Photo by [Liam Briese][2] on [Unsplash][3] [cropped]

Due to recent AI development, memory hardware has become either scarce or expensive. In such a scenario we want to optimize our usage of what we actually have instead of replacing or upgrading.

In this guide, we optimize our RAM capacity by upgrading the zram configuration on Fedora Linux systems by tuning it for better settings for systems with more than 8GB RAM.

### What is zram

The [kernel docs][4] define _zram_ as follows:

> The zram module creates RAM-based block devices named /dev/zram ( = 0, 1, ...). Pages written to these disks are compressed and stored in memory itself. These disks allow very fast I/O and compression provides good amounts of memory savings. Some of the use cases include /tmp storage, use as swap disks, various caches under /var and maybe many more. 🙂

This means it is a very effective way to get more usable memory out of your existing memory. The compression comes with the cost of a bit of CPU usage. On capable machines this is hardly felt.

### What Fedora actually uses

Fedora ships a _zram_ config since [Fedora 33][5] via _zram-generator_.

On Fedora 33 the max _zram_ size was tied to half physical RAM up to 4GB. Starting with [Fedora 34][6] it was moved up to physical RAM up to 8GB.

The current Fedora _zram_ setup is:

```

    $ cat /usr/lib/systemd/zram-generator.conf
    # This config file enables a /dev/zram0 device with the default settings:
    # — size — same as available RAM or 8GB, whichever is less
    # — compression — most likely lzo-rle
    #
    # To disable, uninstall zram-generator-defaults or create empty
    # /etc/systemd/zram-generator.conf file.
    [zram0]
    zram-size = min(ram, 8192)

```

Which results in this:

```

    $ zramctl
    NAME       ALGORITHM DISKSIZE  DATA COMPR TOTAL STREAMS MOUNTPOINT
    /dev/zram0 lzo-rle         8G    4K   80B   12K         [SWAP]

```

For a quick analysis of the provided file:

  * _[zram0]_ is the name of the device. Since multiple devices may be created, they are numbered. Most likely you only really need one.
  * _zram-size_ : _ram_ is effectively your actual RAM amount. _8192_ means the specified amount of RAM in MiB and the _min_ function chooses the smaller amount between its parameters.
  * you can actually use arithmetical operators on _zram-size_ (such as _+_ , _-_ , _*_ , _/_ ) among others, check _man zram-generator.conf_ for more info
  * No _compression-algorithm_ value is given so the default is used.



The list of zram compression algorithms available on Fedora's Linux 7.3.x kernel is shown as follows:

```

    $ cat /sys/block/zram0/comp_algorithm
    [lzo-rle] lzo lz4 lz4hc zstd deflate 842

```

### How can we optimize

For systems with greater than 8GB RAM, we can optimize in two ways, bigger zram size or better compression algorithm.

For _zram-size_ there are two main choices. The safe choice of using the exact same size as the physical RAM ( _ram_ ), or for specific workloads requiring a lot there is the option of using a zram size of double the physical RAM ( _ram * 2_ ). Doubling should work fine as long as the user can deal with its potential drawbacks. These include the possibility of needing the OOM (Out Of Memory) killer to rescue the system in the worst scenario. In this guide we will use zram size as the exact same as physical RAM.

For compression the choice is way easier, _zstd_ fits basically all relevant scenarios with virtually no drawback (as long as we assume a potent enough CPU). For zstd you should expect a compression ratio of 2:1 as a conservative baseline and from 3:1 to 4:1 typically.
This should mean a 32GB zram compressed disk can take 16GB of physical space in the conservative scenario and take 10.7GB to 8GB of physical space in the typical scenario.

### Setting up our new zram

Files in _/usr/lib_ shipped with the system are overridden with an equivalent file which appears in _/etc_. Therefore, we want to create a _/etc/systemd/zram-generator.conf_ override like this:

```

    $ cat /etc/systemd/zram-generator.conf
    [zram0]
    zram-size = ram
    compression-algorithm = zstd

```

It is possible to restart the _zram_ on a running system to actually use the new parameters. However, the recommendation is to restart the system. This is particularly important depending on how much memory is currently in use.

Checking the result :

```

    $ zramctl
    NAME       ALGORITHM DISKSIZE  DATA COMPR TOTAL STREAMS MOUNTPOINT
    /dev/zram0 zstd         31,1G    4K   64B   20K         [SWAP]

```

### Swappiness and VM parameters

The next step is "swappiness". On a common Linux system, the system will try to keep things on RAM as much as possible. It will only swap to disk when the RAM is getting full. When that occurs it will keep moving stuff between RAM and disk as needed.

However, since we are using _zram_ , it acts as a swap target but is actually a compressed RAM disk that is backed by your physical RAM. In this case we want the system to be eager to swap to zram instead of using it as a last resort.

For this we can use the following _sysctl_ settings:

```

    $ cat /etc/sysctl.d/99-vm-zram-parameters.conf
    vm.swappiness = 180
    vm.watermark_boost_factor = 0
    vm.watermark_scale_factor = 125
    vm.page-cluster = 0

```

Apply live with:

```

    # sysctl --system

```

### What else can be done?

_zram_ also supports recompression:

> With CONFIG_ZRAM_MULTI_COMP, zram can recompress pages using alternative (secondary) compression algorithms. The basic idea is that alternative compression algorithm can provide better compression ratio at a price of (potentially) slower compression/decompression speeds. Alternative compression algorithm can, for example, be more successful compressing huge pages (those that default algorithm failed to compress). Another application is idle pages recompression - pages that are cold and sit in the memory can be recompressed using more effective algorithm and, hence, reduce zsmalloc memory usage.

This can be used for an interesting use case. Let's say you use two algorithms. You can use a faster one with worse compression ratio as the main one, and set up a slower but with better compression ratio algorithm for recompression. This would mean you have a better equilibrium between speed and compression.

There's only one issue which makes this out of scope for this guide and why it is only being briefly touched on. While it is possible to set up the recompression algorithms via _zram-generator_ , you need to provide your own mechanism to actually trigger the recompression step. This can be done by the manual creation of a purpose-built systemd timer and service. Such a pre-built approach is not available on Fedora officially.

Users interested in this approach are urged to do their own research on the topic.

### Conclusion

With the information presented here, you should get more usable RAM available by means of compressed RAM.

Advanced users may also want to investigate the two advanced scenarios (double zram size and recompression) and evaluate if they are a good fit for their systems.

### AI Statement

The initial draft of this article was produced artisanally by a human, however parts of the process may have been augmented by AI.

AI was used in the analysis of the available data (though cross-referenced with external sources) and as part of fact checking and post-draft writing checks (wording and typos).

As a personal belief of the original author about technical writing, keeping the style of writing intact is of utmost importance, and thus restricts the AI control over the content.

--------------------------------------------------------------------------------

via: https://fedoramagazine.org/optimize-zram-setup-for-high-ram-systems-8gb-ram/

作者：[Mateus Rodrigues Costa][a]
选题：[lujun9972][b]
译者：[译者ID](https://github.com/译者ID)
校对：[校对者ID](https://github.com/校对者ID)

本文由 [LCTT](https://github.com/LCTT/TranslateProject) 原创编译，[Linux中国](https://linux.cn/) 荣誉推出

[a]: https://fedoramagazine.org/author/mateusrodcosta/
[b]: https://github.com/lujun9972
[1]: https://fedoramagazine.org/wp-content/uploads/2026/12/zram_optimization-816x345.jpg
[2]: https://unsplash.com/@liam_1?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText
[3]: https://unsplash.com/photos/black-ram-stick-XIqWVbtftIs?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText
[4]: https://docs.kernel.org/admin-guide/blockdev/zram.html
[5]: https://fedoraproject.org/wiki/Changes/SwapOnZRAM
[6]: https://fedoraproject.org/wiki/Changes/Scale_ZRAM_to_full_memory_size
