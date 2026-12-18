# mutinyos-pkg

The package manager, in the spirit of KISS. It has one job: fetch a package
from the network and install it, or remove it.

224 lines of POSIX sh across six files. It works against any KISS style recipe
tree, so it does not depend on the rest of MutinyOS.

## the interface

```
pkg install <name>    resolve deps, fetch, unpack into MUTINY_ROOT, write a manifest
pkg remove <name>     read the manifest, delete what it lists
pkg list              one installed package name per line
pkg search <word>     "name version" for every recipe whose name or version matches
pkg fetch <name>      download the sources and stop, install nothing
```

The usage line it prints on a mistake is:

```
usage: pkg install|remove|fetch <name>, pkg list|search <word>
```

| invocation                            | result                              | exit |
| ------------------------------------- | ----------------------------------- | ---- |
| no argument                           | usage                               | 1    |
| unknown subcommand, with or without an argument | usage                      | 1    |
| `install`, `remove`, `fetch` with no name     | usage                        | 1    |
| `search` with no word                 | usage                               | 1    |
| `install ""`                          | usage                               | 1    |
| `list`                                | installed names, or nothing         | 0    |

`list` takes no argument and ignores any it is given. A name that has no recipe
gives `repo: no recipe for <name>` and exit 1. `remove` on a package that is
not installed gives `pkg: <name> is not installed` and exit 1.

## the three variables

| variable       | meaning                            | if unset                           |
| -------------- | ---------------------------------- | ---------------------------------- |
| `MUTINY_REPO`  | path to a `repo` checkout          | `pkg: MUTINY_REPO is not set`, exit 1 |
| `MUTINY_ROOT`  | where packages get installed       | `pkg: MUTINY_ROOT is not set`, exit 1 |
| `MUTINY_BUILD` | download cache                     | defaults to `/tmp/mutiny-build`    |

The two checks run before any work starts, and after the argument check, so a
missing argument prints the usage line even when the variables are unset too.
An empty string counts as unset. `MUTINY_BUILD` has to be a real writable
directory. On an installed system that means on the disk, not on the tmpfs,
or a reboot throws the cache away.

`PKG_LIB` is a fourth, optional one. If it is set it is used as the directory
the lib files are sourced from, which is how the tests point at a copy.

## what a recipe is

A directory under `$MUTINY_REPO/<category>/<name>/` holding three files:

```
version     one number, one line
sources     one url per line
depends     one package name per line, may be empty
```

No json, no yaml, no control file, no maintainer field. The categories
searched are `core` and `extra`, in that order, and `core` wins if a name is
in both. `recipe_list` walks both, so a name in both categories is printed
twice and `search` reports it twice.

A recipe that genuinely has to unpack and build something also carries a
`build` script, which pkg runs with `MUTINY_ROOT` set. None of the three
recipes in `repo/core` has one.

## what install does, step by step

1. `recipe_find` the name. Fail if there is no recipe.
2. `deps_resolve` it. The walk is depth first and the output is in post order,
   so a dependency is installed before the package that wants it. Anything
   already installed is skipped with `<name> is already installed`.
3. `fetch` every url in `sources` into `$MUTINY_BUILD/<name>/`, named after
   the last path element of the url.
4. If the recipe has a `build` script, unpack into `$MUTINY_BUILD/<name>/src`
   and run the script there. Otherwise unpack straight into `$MUTINY_ROOT`
   and record the paths the tarball lists.
5. With a `build` script the manifest is the difference between a `find .`
   of `$MUTINY_ROOT` taken before and after, so it holds exactly what the
   script put there.
6. Write the manifest, sorted and unique, to
   `$MUTINY_ROOT/var/lib/pkg/<name>/files`, one path per line.
7. Print one line: `<name> installed, <n>k`.

`pkg fetch` is steps 1 and 3 only. It downloads into the cache and writes no
manifest.

On an installed system:

```
# pkg install dash
dash installed, 2864k
```

## what remove does

1. Read `$MUTINY_ROOT/var/lib/pkg/<name>/files`.
2. Work out which of those paths another installed manifest also claims, with
   one `grep -hxF` over every `files` under `var/lib/pkg`. A path that shows
   up twice is left alone.
3. Walk the manifest in reverse order. Reverse, so a directory is empty by
   the time `rmdir` reaches it. A directory gets `rmdir`, a file gets `rm -f`,
   and a path that is already gone is skipped.
4. Delete the manifest directory with `rm -rf` and print `<name> removed`.

The manifest is the whole database. There is no sqlite and no state file
beyond it.

## error messages

| message                                              | when                                             |
| ---------------------------------------------------- | ------------------------------------------------ |
| `pkg: dependency cycle at <name>`                    | the `depends` graph has a cycle                  |
| `repo: no recipe for <name>`                         | no recipe dir in `core` or `extra`               |
| `fetch: tls is not available, <url> is https`        | the url starts with `https://`                   |
| `fetch: tls is not available, <url> redirects to https` | wget's output mentions an https url           |
| `fetch: cannot get <url>`                            | wget failed, or it wrote an empty file           |
| `pkg: cannot resolve <name>`                         | step 2 of install failed                         |
| `pkg: cannot install <name>`                         | fetch, unpack or the manifest failed             |
| `pkg: cannot fetch <name>`                           | `fetch` found no recipe or could not download    |
| `pkg: <name> is not installed`                       | `remove` found no manifest                       |
| `pkg: another pkg is running`                        | the lock directory already exists                |
| `pkg: MUTINY_REPO is not set`                        | the variable is unset or empty                   |
| `pkg: MUTINY_ROOT is not set`                        | the variable is unset or empty                   |

Errors go to stderr with a short prefix. No stack traces and no colours.

A cycle is an error and pkg stops. It does not try to break one. `deps_walk`
keeps the chain it is in in `deps_path` and everything it has already printed
in `deps_done`, so a package that shows up twice as a dependency is only
installed once.

## the lock

```
mkdir "$MUTINY_BUILD/.lock"    # refuse if it exists
trap 'rmdir "$MUTINY_BUILD/.lock" 2>/dev/null' EXIT
```

`install`, `remove` and `fetch` take it. `list` and `search` do not, because
they only read. There are no pid files.

The trap is on `EXIT`, so the lock is released after a successful run and
after a failed one, which covers every error in the table above. It is not
released if the process is killed with a signal that skips the trap, for
example `kill -9`. The lock is then a stale empty directory and the next run
says `pkg: another pkg is running` until someone removes it by hand.

## layout

```
bin/pkg            the only entry point, 119 lines
lib/pkg/repo       recipe_find, recipe_list, recipe_field, repo_root
lib/pkg/checksum   checksum_of, checksum_verify
lib/pkg/fetch      fetch
lib/pkg/tar        tar_pack, tar_unpack
lib/pkg/deps       deps_of, deps_resolve, deps_walk
```

`bin/pkg` sources the five lib files at startup and nothing else runs. Each
lib file is a set of POSIX sh functions with no shebang, and none of them is
executed directly. All six files pass `dash -n`.

| lib file      | what it is for                                                |
| ------------- | ------------------------------------------------------------- |
| `repo`        | the recipe tree: find a recipe, list them, read one field      |
| `checksum`    | sha256 through busybox `sha256sum`                             |
| `fetch`       | `wget -O`, with the https checks in front of it                |
| `tar`         | pack and unpack, no `-z`, tar autodetects                      |
| `deps`        | depth first walk of `depends`, post order output               |

Some of this is not on the install path yet. `checksum_of` and
`checksum_verify` are written and work, but no recipe carries a checksum and
`bin/pkg` never calls them. `tar_pack` is there for making a tarball and the
install path only ever unpacks. `repo_root` only prints `$MUTINY_REPO`, which
nothing asks it for.

## the http constraint

`fetch` calls a static busybox `wget`, which has no tls, and a minimal musl
image has no openssl. So pkg reaches only mirrors that still serve plain
http. That is why the recipes point at mirrors that do.

Two cases are caught. A url that starts with `https://` is refused before wget
runs at all. A url that is plain http but answers a redirect to https is
caught by looking at wget's output, since busybox wget dies on the redirect
and gnu wget upgrades to https silently. Either way the partial file is
deleted and the message says which case it was.

`tar_unpack` runs `tar -xf` with no compression flag, so it handles gz, bz2
and xz as long as the busybox build has the decompressors in it. The busybox
binary this was tested against unpacks all three.
