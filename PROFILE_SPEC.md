# TuxEdu Profile Specification

**Version:** 1.0
**Schema:** 1

> **A TuxEdu Profile describes a workstation, not a user.**

---

# Overview

A TuxEdu Profile describes the intended purpose of a workstation rather than its user.

Profiles define complete software environments for specific workstations, computer labs, or educational purposes.

They are data files consumed by multiple components of the TuxEdu ecosystem.

Current consumers:

- TuxEdu Welcome
- TuxEdu Software Center

Future consumers:

- TuxEdu Server
- TuxEdu Cloud

Profiles contain no executable code.

---

# File Format

Profiles are UTF-8 encoded JSON files.

Examples:

```
lab-inf03.json
lab-inf02.json
teacher-mathematics.json
teacher-geography.json
```

---

# Required Fields

| Field | Type | Description |
|--------|------|-------------|
| schema | integer | Profile schema version |
| id | string | Unique profile identifier |
| name | string | Human-readable profile name |
| description | string | Profile description |
| category | string | Functional category |
| type | string | Profile type |
| version | string | Profile version |
| packages | array | List of software packages |

---

# Profile Types

Currently supported:

```
student-lab
teacher
custom
```

Future versions may introduce additional profile types.

---

# Categories

Examples:

```
informatyka
matematyka
fizyka
chemia
biologia
geografia
robotyka
cad
multimedia
```

Categories are intended for grouping and filtering profiles.

---

# Package Definition

Each package is represented as a JSON object.

## Required fields

| Field | Type | Description |
|--------|------|-------------|
| id | string | Package identifier |
| source | string | Package source |
| install | string | Installation policy |

## Optional fields

| Field | Type | Description |
|--------|------|-------------|
| provider | string | Provider used for installation |
| filename | string | Filename pattern used by the provider |
| website | string | Official download page |

---

# Package Sources

Supported values:

```
apt
flatpak
tuxedu
provider
```

Meaning:

- **apt** — Debian package
- **flatpak** — Flatpak package
- **tuxedu** — native TuxEdu package
- **provider** — software installed through a provider

---

# Installation Policy

Supported values:

```
required
recommended
optional
```

Meaning:

- **required** — always installed
- **recommended** — selected by default
- **optional** — available for manual installation

---

# Providers

Some software cannot be redistributed by TuxEdu due to licensing restrictions.

Such software should use the **provider** mechanism.

Example:

```json
{
    "id": "mysql-workbench",
    "source": "provider",
    "provider": "deb",
    "filename": "mysql-workbench*.deb",
    "website": "https://dev.mysql.com/downloads/workbench/",
    "install": "optional"
}
```

Providers define **how** software is installed.

Profiles define **what** software should be installed.

The provider implementation is intentionally separated from profile definitions.

---

# Naming Convention

Recommended filenames:

```
teacher-<subject>.json
lab-<purpose>.json
custom-<name>.json
```

Examples:

```
teacher-mathematics.json
teacher-geography.json

lab-inf02.json
lab-inf03.json
lab-robotics.json

custom-school-lab.json
```

---

# Design Principles

TuxEdu Profiles follow these principles:

- Profiles describe workstations, not users.
- Profiles define complete software environments.
- Profiles reflect educational requirements rather than personal preferences.
- Profiles are application-independent.
- Profiles remain human-readable.
- The same profile can be consumed by multiple TuxEdu components.
- Backward compatibility should be preserved whenever possible.

---

# Example

```json
{
    "schema": 1,
    "id": "lab-inf03",
    "name": "Kwalifikacja zawodowa INF.03",
    "description": "Tworzenie i administrowanie stronami internetowymi, aplikacjami internetowymi oraz bazami danych.",
    "category": "informatyka",
    "type": "student-lab",
    "version": "1.0",

    "packages": [
        {
            "id": "com.google.Chrome",
            "source": "flatpak",
            "install": "required"
        },
        {
            "id": "com.visualstudio.code",
            "source": "flatpak",
            "install": "required"
        },
        {
            "id": "tamp",
            "source": "apt",
            "install": "required"
        },
        {
            "id": "gimp",
            "source": "apt",
            "install": "required"
        },
        {
            "id": "inkscape",
            "source": "apt",
            "install": "required"
        },
        {
            "id": "git",
            "source": "apt",
            "install": "required"
        },
        {
            "id": "io.dbeaver.DBeaverCommunity",
            "source": "flatpak",
            "install": "recommended"
        },
        {
            "id": "mysql-workbench",
            "source": "provider",
            "provider": "deb",
            "filename": "mysql-workbench*.deb",
            "website": "https://dev.mysql.com/downloads/workbench/",
            "install": "optional"
        }
    ]
}
```
