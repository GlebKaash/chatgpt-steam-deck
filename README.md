# ChatGPT Desktop on Steam Deck (SteamOS)

[Русская версия](README.ru.md)

A guide to manually installing and updating the **official ChatGPT Desktop app (including Codex)** on Steam Deck in KDE Desktop Mode, without sudo, pacman or modifying the SteamOS system partition.

## What was actually tested

On December 24, 2026, I manually updated an existing user-local Arch-package installation on a Steam Deck (x86_64) to version **26.1218.51550**.

| Check | Result |
| --- | --- |
| Download official Arch package | Confirmed |
| Verify detached signature and public key fingerprint | Confirmed |
| Back up the existing Codex profile | Confirmed |
| Extract the package and check direct library dependencies | Confirmed |
| Launch the new build | Confirmed |
| Existing sign-in survives | Confirmed |
| Move the new build into the original path | Confirmed |
| Create KDE launcher and set the extracted official icon | Commands completed |
| Access to all existing local projects | Confirmed |
| Clean installation | Confirmed |
| Gaming Mode / automatic updates | Not tested |

The detailed steps reproduce my manual **update** process. I also confirm that a clean installation works. The underlying extraction method was originally documented by [Exdraui](https://github.com/openai/codex/discussions/41527#discussioncomment-19293304).

### Clean installation

Follow steps 2–4 to download and verify the package. If there is no previous installation or existing profile, skip steps 1 and 5. In step 6, extract directly to a new, empty `~/.local/opt/chatgpt-arch-test` directory instead of `chatgpt-new`; adjust the two paths in the dependency check accordingly. Launch the binary from that directory and sign in. Skip the renames and cleanup in step 8, then follow step 9 for a KDE launcher. Do not overwrite any existing profile or application directory.

## 1. Check your existing installation

Switch to Desktop Mode and open Konsole:

```bash
command -v chatgpt
readlink -f ~/.local/bin/chatgpt
ls -lah ~/.local/opt/
grep -E '^(Exec|Icon)=' ~/.local/share/applications/*chatgpt*.desktop
```

My previous build was located at:

```text
~/.local/opt/chatgpt-arch-test
```

No matching launcher or command was found at this stage. If your installation uses a different path, do not blindly copy the rename or delete commands below.

## 2. Find the current official Arch release

Download the official installer script **without executing it**:

```bash
cd ~/Downloads
curl -fL -o install-arch.sh https://persistent.oaistatic.com/codex-app-prod/linux/install-arch.sh
grep -nEi 'version|pkg\.tar|https://|x86_64' install-arch.sh
```

At the time of this test, it listed these releases:

```text
26.1218.51550  26.1218.42203  26.1215.61830
```

I used the first release. For future releases, inspect the current script and adjust the version, URLs and expected signing fingerprint. Do not execute the script with sudo on SteamOS.

## 3. Download the package

The following downloads the exact build used during the session, not a floating latest URL:

```bash
cd ~/Downloads
curl -fL --retry 2 -O https://persistent.oaistatic.com/codex-app-prod/linux/arch/26.1218.51550/x86_64/chatgpt-bin-26.1218.51550-1-x86_64.pkg.tar.zst
ls -lh chatgpt-bin-26.1218.51550-1-x86_64.pkg.tar.zst
sed -n '1,100p' install-arch.sh
```

## 4. Verify the detached signature

The commands below are the verification procedure used in this session. They use a temporary GPG home and do not import the key into the system keyring.

```bash
(
  set -e
  cd ~/Downloads
  BASE="https://persistent.oaistatic.com/codex-app-prod/linux/arch/26.1218.51550"
  PKG="chatgpt-bin-26.1218.51550-1-x86_64.pkg.tar.zst"

  curl -fL -O "$BASE/repository-signing-key.gpg"
  curl -fL -O "$BASE/x86_64/$PKG.sig"

  VERIFY=$(mktemp -d)
  chmod 700 "$VERIFY"

  FPR=$(gpg --homedir "$VERIFY" --batch --show-keys --with-colons repository-signing-key.gpg | awk -F: '$1=="pub"{p=1} $1=="sub"{p=0} $1=="fpr" && p{print $10;p=0}')

  test "$FPR" = "3BFA0E4AE8B8CC16A2D9BA684A3B4A566C4660E4" || {
    echo "ERROR: fingerprint mismatch"
    exit 1
  }

  gpg --homedir "$VERIFY" --batch --import repository-signing-key.gpg
  gpg --homedir "$VERIFY" --batch --verify "$PKG.sig" "$PKG"
)
```

Expected result: a good signature by “Codex Linux Repository” with fingerprint matching the official installer downloaded on the test date. GPG may warn about the key not being certified by a trusted signature; the fingerprint was checked separately. Do not continue if the fingerprint or signature fails. Do not assume the same key is valid for future releases without checking official metadata.

## 5. Locate and back up the existing data

Locate relevant directories and check storage:

```bash
find ~/.config ~/.local/share ~/.cache ~/.codex \
  -maxdepth 2 -type d \
  \( -iname '*chatgpt*' -o -iname '*codex*' -o -name '.codex' \) \
  2>/dev/null
du -sh ~/.local/opt/chatgpt-arch-test
df -h ~
```

I found `~/.config/Codex` and `~/.codex`.

Fully quit ChatGPT and Codex before copying their data.

```bash
BACKUP="$HOME/.local/backups/chatgpt-$(date +%Y%m%d-%H%M%S)"
mkdir -p -m 700 "$BACKUP"
cp -a ~/.config/Codex ~/.codex "$BACKUP/"
du -sh "$BACKUP"
```

My backup was approximately 1.1 GB. **Do not publish your own backup:** it may contain authentication information and private metadata. This is a profile backup, **not** a backup of arbitrary project folders elsewhere on disk.

## 6. Extract and check the new build beside the old one

```bash
mkdir -p ~/.local/opt/chatgpt-new
tar --zstd -xf ~/Downloads/chatgpt-bin-26.1218.51550-1-x86_64.pkg.tar.zst \
  -C ~/.local/opt/chatgpt-new

ls -lh ~/.local/opt/chatgpt-new/usr/lib/chatgpt/ChatGPT
ldd ~/.local/opt/chatgpt-new/usr/lib/chatgpt/ChatGPT | grep 'not found'
```

On my device, the executable was 321 MB and no missing direct libraries were reported. A grep exit status of 1 with no output is expected here. This does not guarantee every runtime dependency or feature works.

## 7. Launch and test the new build

```bash
~/.local/opt/chatgpt-new/usr/lib/chatgpt/ChatGPT
```

The app launched successfully and my previous login persisted. I confirm that I retained access to all my old projects.

Before replacing the old version, independently check existing chats, Codex projects, access to local project files and the displayed version. A new build may migrate shared profile data.

## 8. Replace the old build

Fully quit ChatGPT. Only continue if the current, new and backup paths are correct. Make sure `chatgpt-old` does not already exist. I performed these two renames on my Steam Deck:

```bash
mv ~/.local/opt/chatgpt-arch-test ~/.local/opt/chatgpt-old
mv ~/.local/opt/chatgpt-new ~/.local/opt/chatgpt-arch-test
```

The new executable now occupies the original path:

```bash
~/.local/opt/chatgpt-arch-test/usr/lib/chatgpt/ChatGPT
```

Keep the old directory until you are satisfied with the new build. Do not delete `~/.codex`, `~/.config/Codex`, project folders or the profile backup. Any rollback after a profile migration may require separately restoring the profile backup; I did not separately test that restoration.

### Optional cleanup (only after verification)

The old directory on my Steam Deck contained standard extracted Arch package entries: `.BUILDINFO`, `.INSTALL`, `.MTREE`, `.PKGINFO`, `etc`, and `usr`.

Inspect before deleting:

```bash
ls -lah ~/.local/opt/chatgpt-old
```

Only once you confirm it contains no project or user files, the cleanup command is:

```bash
rm -rf -- ~/.local/opt/chatgpt-old
```

This removes that directory permanently. It does not target external project directories or the profile backup.

## 9. Create a KDE launcher

I created a per-user launcher using these commands:

```bash
mkdir -p ~/.local/share/applications
cat > ~/.local/share/applications/chatgpt.desktop <<EOF_LAUNCHER
[Desktop Entry]
Name=ChatGPT
Exec=$HOME/.local/opt/chatgpt-arch-test/usr/lib/chatgpt/ChatGPT
Icon=applications-internet
Type=Application
Terminal=false
Categories=Network;Utility;
EOF_LAUNCHER
```

Then I found the official icon inside the extracted package:

```bash
find ~/.local/opt/chatgpt-arch-test/usr/share \
  -type f \( -iname '*.png' -o -iname '*.svg' \)
```

I found `usr/share/pixmaps/chatgpt.png` under the app directory. I updated the launcher and rebuilt the KDE cache:

```bash
sed -i "s|^Icon=.*|Icon=$HOME/.local/opt/chatgpt-arch-test/usr/share/pixmaps/chatgpt.png|" ~/.local/share/applications/chatgpt.desktop
kbuildsycoca6
```

**Congratulations!**
