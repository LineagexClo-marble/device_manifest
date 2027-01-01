## Branches

| Branch | Kernel |
| --- | --- |
| `cnb` | 5.10 |
| `cnb-6.6` | 6.6 |

Use only one of them at a time.

## Requirements

Before you begin, ensure your system meets the following requirements:

- [Repo](https://source.android.com/docs/setup/reference/repo)
- [Git](https://git-scm.com/)
- Git Large File Storage (Git LFS)

## Initializing the Source

In an empty folder, initialize the Neoteric-OS source. `--git-lfs` is required, as some vendor blobs are stored in Git LFS:

```bash
repo init --depth=1 --git-lfs -u https://github.com/Neoteric-OS/android_manifest -b cnb
```

## Adding the Local Manifest

1. Create the local manifests directory:

    ```bash
    mkdir -p .repo/local_manifests
    ```

2. Clone the local manifest repository:

    ```bash
    git clone -b cnb-6.6 https://github.com/LineagexClo-marble/device_manifest.git .repo/local_manifests
    ```

3. Sync device-specific sources:

    ```bash
    repo sync --force-sync --current-branch --no-clone-bundle --no-tags -j$(nproc --all)
    ```

## Building

Run these from the root of the ROM source, in the same terminal:

1. Load the build commands. Do this once in every new terminal:

    ```bash
    source build/envsetup.sh
    ```

2. Choose the device and build type:

    ```bash
    lunch marble-cp2a-userdebug
    ```

    | Part | Meaning |
    | --- | --- |
    | `marble` | Device (product) name |
    | `cp2a` | Android release configuration used by Neoteric-OS `cnb` |
    | `userdebug` | Build type: like `user`, but with `adb root` available for debugging |

    `lunch marble-userdebug` also works, since `cp2a` is the default release.

3. Build the ROM:

    ```bash
    m bacon
    ```

    `m` starts the build and `bacon` is the target that packs everything into a flashable zip. To limit the number of parallel jobs, for example when the machine runs out of memory, use `m bacon -j8`.

When it finishes, the zip is at:

```text
out/target/product/marble/Neoteric-OS_marble-<version>-<date>.zip
```

To build again after changing or syncing sources, repeat the same steps. Only what changed is rebuilt.

## Device Information

- Device: POCO F5 / Redmi Note 12 Turbo
- Codename: marble
- Platform: Qualcomm Snapdragon 7+ Gen 2 (SM7475)
- ROM: Neoteric-OS (`cnb`)
- Kernel: 6.6
