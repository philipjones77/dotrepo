# PC-PHILIP-WINDOWS maintenance and repository reconciliation

Date: 2026-12-11. Times below are America/Chicago.

The original installer queues completed by 09:24. Final font repair and
PowerToys installation completed at 12:38. No Windows restart was performed.
These are observations on this machine, not installation instructions or
compatibility evidence for PhilipSecond.

## Hardware and preserved configuration

- ASUS ROG Zephyrus M16 GU604VI, Intel i9-13900H, 16 GB RAM.
- NVIDIA RTX 4070 Laptop GPU, 8 GB VRAM, plus Intel integrated graphics.
- WSL memory/swap limits remain 8 GB/8 GB. Existing Python environments and
  the older CUDA 13.3 installation were preserved.
- The user does not use a VPN. No VPN was configured.
- Credentials, SSH private keys, passkeys and application profiles were not
  copied between machines.

## Completed software updates

| Component | Installed result |
| --- | --- |
| WSL platform | 3.0.5.0 |
| Running WSL kernel | 6.18.58.1-microsoft-standard-WSL2 |
| Ubuntu | 24.04.5 LTS; 244 packages upgraded |
| NVIDIA Studio driver | 621.47 |
| NVIDIA App | 11.0.9.585 |
| CUDA toolkit | 13.5.1; NVCC reports 13.5.79 |
| Nsight Compute / Systems | 2026.4.1 / 2026.6.1.251 |
| Docker Desktop | 4.102.0 |
| GitHub Copilot desktop / CLI | 1.6.2 / 1.0.124 |
| Claude Desktop | 19.9903.1 |
| ChatGPT Windows package (OpenAI.Codex) | 26.1209.2433.0 |
| GitHub Desktop | 4.0.0 |
| Windows Git / GitHub CLI | 2.56.1.2 / 2.106.1 |
| PowerShell / Node | 7.7.1 / 24.24.0 |
| Windows npm / uv / Google Cloud CLI | 11.21.3 / 0.13.14 / 595.0.0 |
| Teams / OneDrive | 26304.1215.5447.8183 / 26.213.1101.0009 |
| Box / Acrobat | 2.56.275 / 26.003.22210 |
| OpenSSH | 10.4.0.0 |
| Visual Studio 2022 | Update succeeded; installation version 17.14.37930.15 |
| Office | 16.0.20527.20196 |
| PowerToys | 0.102.3290 |

.NET and VC++ runtimes, Java 21, TightVNC, ripgrep and VS Code extensions were
also updated. The Codex startup timeout patch and self-test were applied.
Retain the startup guard and reapply the patch after relevant Codex updates.

WSL CLI updates included Codex 0.177.1, Claude Code 2.1.345, Gemini 0.73.0,
Antigravity 1.5.29 and Copilot 1.0.124. WSL Node is 24.24.0, npm 12.2.3,
and uv 0.13.14. No local model weights were downloaded.

The online Windows Update scan at 07:19 succeeded with zero pending updates.
The final WinGet check after PowerToys installation offered no upgrades.
This does not establish update status for every application outside WinGet.

## WSL compaction and validation

After checking for active work, Ubuntu's filesystem was trimmed, WSL was shut
down, and `wsl --manage Ubuntu --compact` completed successfully.

- VHDX: `C:\WSL\Ubuntu\ext4.vhdx`.
- Before: 300,072,042,496 bytes (279.46 GiB).
- After: 285,663,559,680 bytes (266.04 GiB).
- Reclaimed: 14,408,482,816 bytes (13.42 GiB).

Ubuntu restarted with a writable root filesystem, clean `dpkg --audit`, working
DNS and NVIDIA access. Before compaction, each of `py314`, `jax314` and `jax315`
detected `cuda:0` and correctly computed the sum of squares of 0 through 9
(285). The environments use JAX 0.12.0.1; the first two use Python 3.14.10,
and `jax315` uses Python 3.15.2. These were focused GPU checks, not full
scientific-library regression suites.

Twelve apt upgrades remain deferred by Ubuntu phasing: dirmngr, gnupg,
gnupg-l10n, gnupg-utils, gpg, gpg-agent, gpg-wks-client, gpgconf, gpgsm, gpgv,
keyboxd and tmux. No explicit apt holds were found. No Ubuntu release upgrade
or wholesale scientific-environment dependency upgrade was performed.

## TeX and desktop repairs

TeX Live updated successfully, rebuilt its formats, and passed an internal
LuaLaTeX/Biber compilation test. An interrupted `geist-font` installation
needed repair. The first repair and update-list commands returned zero despite
reporting a stale MIT mirror; their exit codes alone were insufficient evidence.
The final repair used the verified Illinois CTAN mirror, completed successfully,
and the final update list reported no available updates.

Claude Desktop's old and new desktop processes overlapped, and its saved window
position was on another display. The desktop app was restarted at 19.9903.1
with its existing profile and its window moved to the main screen. The user
confirmed it was visible. Desktop sign-in remains a user action.

The OpenSSH update broadened its Preview firewall rule. Both SSH rules were
restored to Private/LocalSubnet. SSH and TightVNC services were running;
VNC remained bound to `127.0.0.1:5900`.

## Repository reconciliation

All seven requested checkouts were clean and fast-forwarded to their fetched
`origin/main`. Each previous main tip is preserved locally as
`backup/pre-pull-20261211`. No merge conflicts or local-only commits required
resolution, and no builds or scientific tests were run for these pulls.

| Checkout | Resulting main |
| --- | --- |
| `C:\dev\references` | `af41daa6` |
| `C:\dev\thesis` | `43d62d1` |
| `~/projects/IntegralFunctionsJAX` | `4747094` |
| `~/projects/TopoSmplJAX` | `44d216fb` |
| `~/projects/RandomFields77` | `505df249c` |
| `~/projects/data77` | `95eb90e6` |
| `~/projects/arbPlusJAX` | `1903a677f` |

## Remaining actions and evidence

- Restart Windows after saving work; VC++ requested a restart and pending file
  replacements remain. The agent has not restarted the machine.
- The user repaired the Windows Hello PIN, and the WebAuthn API confirmed an
  available platform authenticator. Provider passkey creation/deletion remains
  unverified; complete sensitive account prompts manually.
- Windows GitHub CLI and WSL Claude Code were not signed in when checked.
  Copilot CLI sign-in remains unverified. Other verified connections included
  GitHub SSH in Windows/WSL, WSL GitHub CLI, Windows/WSL Codex, Windows Claude
  Code and Antigravity CLI. These are point-in-time checks, not transferred
  authentication state.
- Temporary `DotrepoMaintenance20261211*` tasks were all idle after completion.
  They have no scheduled triggers; they remain available for inspection/cleanup.

Machine-local scripts, installer results, backups and detailed logs are in
`%USERPROFILE%\.local\state\dotrepo\maintenance-2026-12-11`, with Linux package
logs under `~/.local/state/dotrepo/maintenance-2026-12-11`. In particular,
`finalize-result.json`, `texlive-geist-repair-final.txt` and
`texlive-after-plan-final.txt` supersede the earlier stale-mirror font-repair
claim. Local logs and downloaded installers are not committed to this repo.
