# operator-docker

The Docker image of the GSM bench (ubuntu:24.04), from **one command** and the packages of the PPA:
nothing is compiled when the PPA has them.

The packages are in the apt repository of c54x.org (Ubuntu 24.04; « the PPA » below: it replaces the
Launchpad PPA `ppa:pl4ystore/ppa`, see [osmo-ppa](https://github.com/bbaranoff/osmo-ppa)).

```sh
sudo curl -fsSL https://c54x.org/git/api/packages/c54x/debian/repository.key -o /etc/apt/keyrings/c54x.asc
echo "deb [signed-by=/etc/apt/keyrings/c54x.asc] https://c54x.org/git/api/packages/c54x/debian noble main" | sudo tee /etc/apt/sources.list.d/c54x.list
sudo apt update && sudo apt install operator-docker
operator-docker check                         # docker and its daemon, the disk (buildx, qemu-user-static for --arch)
operator-docker full                          # dsp | grgsm | full (default) -> image operator-full:full
operator-docker dsp --arch arm64 --save       # an arm64 image (buildx + qemu-user-static), and ./docker/operator-full_dsp.tar.gz
operator-docker --dry-run                     # the steps, nothing is done
osmo-build-docker ...                         # the same command (exec operator-docker)
docker run --rm -it operator-full:full
```

| profile | metapackage in the image |
|---|---|
| `dsp` | `operator-dsp`: the bench with the emulated C54x DSP |
| `grgsm` | `operator-grgsm`: the gr-gsm layer 1, no DSP |
| `full` | `operator-full`: both, every module and every tool of the PPA |

## How

`operator-docker` checks the machine, then calls **`operator-full docker PROFILE --image NAME`**
([operator-full](https://github.com/bbaranoff/operator-full)), which runs the build module's
`compile.sh CIBLE=docker` ([build](https://github.com/bbaranoff/build)): its `Dockerfile` installs the profile's
metapackage from the PPA in `ubuntu:24.04` (a module the PPA does not have for that architecture is built
in the image, from its repository). Root, or a member of the docker group.

The `operator-full` command: the one in the `PATH` (package `operator-dsp`), else `$OPERATOR_FULL`, else a
clone of operator-full in `~/.cache/operator-docker`.

## CI

`.github/workflows/operator-docker.yml`: at each push the command checked (shellcheck, dry runs) and the
package built; by hand (`gh workflow run operator-docker -f profil=dsp`) the image, pushed to
`ghcr.io/bbaranoff/operator-full:<profile>-<arch>`.

The other images: [operator-iso](https://github.com/bbaranoff/operator-iso) (live ISO),
[operator-arm](https://github.com/bbaranoff/operator-arm) (SD images).
