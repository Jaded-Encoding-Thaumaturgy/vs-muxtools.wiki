# Getting Started

Some necessities used/needed for essentially every script<br><br>

## Setup

For detailed information on every parameter, check the [docstring](https://github.com/Irrational-Encoding-Wizardry/muxtools/blob/master/muxtools/main.py#L12).

```py
from vsmuxtools import Setup

setup = Setup("01") # This is just the episode number
```

This is used for most if not all workflows in this package and should be set at the start of every script.<br>
Initially it will prompt you to fill out the generated `config.ini` file.

## SRC_FILE

Simple convenience wrapper for sources.

```py
from vstools import core
from vsmuxtools import src_file # Other aliases for this are SRC_FILE and FileInfo

# force_lsmas simply uses lsmashsource if True and otherwise tries to use DGIndexNV
JPBD = src_file(R"F:\BDMV\Main Disc\BDMV\STREAM\00002.m2ts", force_lsmas=True)

# You can also set a initial trim, in this example it'll make the cut clip start at the 24th frame 
# and cut off 24 frames at the end
JPBD = src_file(R"F:\BDMV\Main Disc\BDMV\STREAM\00002.m2ts", trim=(24, -24))

# You can also just set a custom indexing function that takes a path and returns a videonode
JPBD = src_file(R"F:\BDMV\Main Disc\BDMV\STREAM\00002.m2ts", idx = lambda file: core.lsmas.LWLibavSource(file))
```