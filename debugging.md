### Debugging

#### Concolic execution logs

The binary logs of each concolic execution are stored in the disk under the `temp` directory.
We create a sub-directory for each execution. It contains one sub-directory for the logs of each process, and the file with the combined logs of all processes.

Here is an example tree structure of the logs directory:
```
temp
├── execexec1
│   ├── run.trace
│   └── traces
│       └── trace-0.3584589051.1832910849.258744
│           └── proc-0.86.0
├── execexec2
│   ├── run.trace
│   └── traces
│       └── trace-0.3584589051.1832910849.259053
│           └── proc-0.101.0
├── execexec3
│   ├── run.trace
│   └── traces
│       └── trace-0.3584589051.1832910849.259248
│           └── proc-0.112.0
└── execexec4
    ├── run.trace
    └── traces
        └── trace-0.3584589051.1832910849.259407
            └── proc-0.123.0
```

These logs are normally deleted before CutEr exits.
In order to preserve them, pass the `--debug_keep_traces` flag.
```bash
./cuter example foo11 '[[17]]' -r -d 5 --debug_keep_traces
```

Since, they are binary logs, you can use `priv/cuter_print.py` to view a human-readable representation.
```bash
./priv/cuter_print.py temp/execexec1/run.trace
```