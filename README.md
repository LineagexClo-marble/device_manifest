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

## Device Information

- Device: POCO F5 / Redmi Note 12 Turbo
- Codename: marble
- Platform: Qualcomm Snapdragon 7+ Gen 2 (SM7475)
- ROM: Neoteric-OS (`cnb`)
- Kernel: 6.6
