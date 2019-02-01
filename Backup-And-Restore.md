**DO NOT FORGET YOUR PASSWORD** and **BACKUP YOUR KEYSTORE**

# Backup & restore

## Data directory

Everything `pchain` persists gets written inside its data directory (except for the PoW Ethash DAG, see note below).
The default data directory locations are platform specific:

* Mac: `~/Library/Pchain`
* Linux: `~/.pchain`
* Windows: `%APPDATA%\Pchain`

Accounts are stored in the `keystore` subdirectory. The contents of this directories should be transportable between nodes, platforms, implementations (Go).

To configure the location of the data directory, the `--datadir` parameter can be specified. See [CLI Options](https://github.com/pchain-org/pchain/wiki/Command-Line-Options) for more details.


## Upgrades

Sometimes the internal database formats need updating (for example, when upgrade from before 0.9.20). This can be run with the following command (pchain should not be otherwise running):

```
pchain upgradedb
```

## Cleanup

pchain's blockchain and state databases can be removed with:

```
pchain removedb
```

This is useful for deleting an old chain and sync'ing to a new one. It only affects data directories that can be re-created on synchronisation and does not touch the keystore.

## Blockchain import/export

Export the blockchain in binary format with:
```
pchain export <filename>
```

Or if you want to back up portions of the chain over time, a first and last block can be specified. For example, to back up the first epoch:

```
pchain export <filename> 0 29999
```

Note that when backing up a partial chain, the file will be appended rather than truncated.

Import binary-format blockchain exports with:
```
pchain import <filename>
```


And finally: **DO NOT FORGET YOUR PASSWORD** and **BACKUP YOUR KEYSTORE**