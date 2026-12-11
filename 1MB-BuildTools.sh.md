# 1MB-BuildTools.sh

> **Deprecated.** We migrated our servers to PaperMC. This helper remains available for occasional updates.

## Information

This Bash script downloads SpigotMC's BuildTools and builds a Spigot server JAR. The default is Spigot's stable revision. You can request a specific published revision or check which versions are available. The JDK range depends on the selected revision, and the script looks for a compatible installed JDK.

## Download and usage

Download the script into a build directory and run it with Bash. The [Spigot README](https://github.com/mrfdev/1MB/blob/master/Resources/Spigot/README.md) has the current options, requirements, and examples. [Script source](https://github.com/mrfdev/1MB/blob/master/Resources/Spigot/1MB-BuildTools.sh)

```bash
bash 1MB-BuildTools.sh --versions
bash 1MB-BuildTools.sh
bash 1MB-BuildTools.sh --rev 26.4
```

`--versions` checks Spigot's metadata and exits. Run `--reset` by itself between builds to clear the local BuildTools workspace and cache. Built Spigot JARs and their backups stay in place.

## Support

Report issues through the [1MB issue tracker](https://github.com/mrfdev/1MB/issues).
