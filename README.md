# PlanSK Arch Linux Repository

A personal binary package repository for Arch Linux (`x86_64`).

## Available packages

| Package | Description | Upstream |
|---|---|---|
| `noteriv-git` | Modern Markdown editor | [Noteriv](https://github.com/thejacedev/Noteriv) |
| `incy` | INCY Client | [INCY](https://incy.cc) |

Packages are obtained from their respective upstream sources, verified, and signed with the PlanSK repository signing key before publication.

- **Noteriv:** the upstream package signature and SHA-256 checksums are verified.
- **INCY:** the official prebuilt Arch package is downloaded and its published SHA-256 checksum is verified. This checksum verifies file integrity but does not independently authenticate the upstream publisher.

## Repository setup

### 1. Import the repository signing key

Download and locally trust the public key:

```bash
curl -fsSLO https://plansK.github.io/plan-arch-repository/plan-repo-key.asc

sudo pacman-key --add plan-repo-key.asc
sudo pacman-key --lsign-key 282ACAD3370DB60ACE083180BB4054BB7278250D
```

**Key fingerprint:**

```text
282A CAD3 370D B60A CE08 3180
BB40 54BB 7278 250D
```

Always verify the fingerprint before trusting the key.

### 2. Add the repository to pacman

Append the following section to `/etc/pacman.conf`:

```ini
[plan]
SigLevel = Required DatabaseRequired
Server = https://plansK.github.io/plan-arch-repository/x86_64
```

### 3. Synchronize package databases

```bash
sudo pacman -Sy
```

### 4. Install packages

Install Noteriv:

```bash
sudo pacman -S noteriv-git
```

Install INCY:

```bash
sudo pacman -S incy
```

Or install both:

```bash
sudo pacman -S noteriv-git incy
```

## Repository maintenance

The repository is published automatically using GitHub Actions.

The publishing workflow:

1. Downloads the latest Noteriv release and the official INCY Arch package.
2. Verifies the available upstream checksums and the Noteriv signature.
3. Signs both packages with the PlanSK repository signing key.
4. Generates and signs the pacman repository database.
5. Publishes the repository contents to GitHub Pages.

## Signing key

The repository uses a dedicated OpenPGP signing key:

- **User ID:** PlanSK Repository Signing
- **Fingerprint:** `282ACAD3370DB60ACE083180BB4054BB7278250D`
- **Algorithm:** Ed25519
- **Expiration:** 2028-11-28

[Download the public key](https://plansK.github.io/plan-arch-repository/plan-repo-key.asc).

## Links

- [Repository website](https://plansK.github.io/plan-arch-repository/)
- [Noteriv upstream project](https://github.com/thejacedev/Noteriv)
- [INCY upstream releases](https://github.com/INCY-DEV/incy-platforms)

## Disclaimer

This is an independently maintained personal repository. Noteriv and INCY are third-party projects; their names and trademarks belong to their respective owners.

The repository maintainer is not affiliated with or endorsed by the upstream projects.
