Install the stable version of Toplo in current stable [Pharo](https://www.pharo.org) with:

```Smalltalk
EpMonitor disableDuring: [
    [ Metacello new
        baseline: 'Toplo';
        repository: 'github://pharo-graphics/Toplo:master/src';
        onConflictUseIncoming;
        ignoreImage;
        load.
    ] on: MCMergeOrLoadWarning do: [ :warning | warning load ]
]
```

Add Toplo to your project Baseline with:

```Smalltalk
spec baseline: 'Toplo' with: [ spec repository: 'github://pharo-graphics/Toplo:master/src' ].
```

Replace `master` with `dev` to work on the branch for development.