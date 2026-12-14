# kencho_repo

Pacman repository for Kencho. The packages and the database are the files of
the [x86_64 release](https://github.com/M4S4T0-V01D/kencho_repo/releases/tag/x86_64), all
signed. Uploaded by `repo/publish.sh` in the Kencho project.

## Adding the repository

1. Import and trust the signing key. Its fingerprint is
   `F691B1B8E6B1DA41D5105F0C83427572D0847ADD`.

   ```sh
   curl -LO https://github.com/M4S4T0-V01D/kencho_repo/releases/download/x86_64/kencho.gpg
   sudo pacman-key --add kencho.gpg
   sudo pacman-key --finger F691B1B8E6B1DA41D5105F0C83427572D0847ADD
   sudo pacman-key --lsign-key F691B1B8E6B1DA41D5105F0C83427572D0847ADD
   ```

   Check that the fingerprint `--finger` prints matches the one above
   before signing it.

2. Install the keyring package, which keeps the key up to date:

   ```sh
   sudo pacman -U https://github.com/M4S4T0-V01D/kencho_repo/releases/download/x86_64/kencho-keyring.pkg.tar.zst
   ```

3. Add the repository to `/etc/pacman.conf`:

   ```ini
   [kencho_repo]
   Server = https://github.com/M4S4T0-V01D/$repo/releases/download/$arch
   ```

4. Refresh the databases: `sudo pacman -Syu`.
