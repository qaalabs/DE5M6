# Updates and Obsolescence

This is the second half of S21 - "assess for updates and obsolescence".

## Things age without changing

Your pipeline hasn't changed. Everything around it has.

- Python and its libraries
- APIs and connectors
- Databases and data platforms
- Cloud services
- Your organisation's own standards

## Four words that aren't the same

| Term | Means |
|---|---|
| **Outdated** | A newer version exists. Yours may still be fine |
| **Deprecated** | You're told not to build on it - often before it's withdrawn |
| **End of support** | No more fixes, including security fixes |
| **Obsolete** | No longer fit for its purpose |

**Outdated is not obsolete.** Deprecation policies differ by provider, so always check theirs. "Update everything to the latest version" is not a continuous improvement strategy - it's change with risk attached.

## Should we update?

| Check | Ask |
|---|---|
| **Support** | Is our version still supported? |
| **Security** | Does the update fix a vulnerability that affects us? |
| **Compatibility** | Will it break anything else we use? |
| **Value** | What do we actually gain? |
| **Effort and risk** | Testing, migration, how do we roll back? |

## Possible decisions

- **Update** it
- **Replace** it with something else
- **Retain and monitor** - keep it, keep an eye on it
- **Plan a migration** for later

Write down why - and when you'll look again.

## Try it ~ what have we got?

In a terminal on your VM, list what's installed. This is your inventory:

```text
pip list
```

Then list what has a newer version available (this needs internet access to the package index):

```text
pip list --outdated
```

The output looks something like this (versions are examples):

```text
Package    Version  Latest   Type
---------- -------- -------- -----
numpy      1.26.4   2.3.5    wheel
pandas     2.1.4    2.3.3    wheel
requests   2.31.0   2.32.5   wheel
```

Something on the second list - so what? A newer version existing is **not** evidence that yours is unsupported. Pick one package, find its release notes, and work through the "Should we update?" table.

- A **major** version jump (1 to 2) usually means breaking changes - the update itself carries risk
- A **minor** jump (2.31 to 2.32) often includes security fixes

Neither tells you on its own whether to update.
