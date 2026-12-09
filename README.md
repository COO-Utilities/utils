# COO-Utilities / utils

[![Test all](https://github.com/COO-Utilities/utils/actions/workflows/test_all.yml/badge.svg?branch=main)](https://github.com/COO-Utilities/utils/actions/workflows/test_all.yml)
[![Pylint](https://github.com/COO-Utilities/utils/actions/workflows/pylint.yml/badge.svg?branch=main)](https://github.com/COO-Utilities/utils/actions/workflows/pylint.yml)
![Python](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12%20%7C%203.13%20%7C%203.14-blue)
![Utilities](https://img.shields.io/badge/utilities-26-informational)

An umbrella repository that collects the low-level hardware utilities of the
[COO-Utilities](https://github.com/COO-Utilities) organization as git submodules,
so they can be checked out, installed, and tested together.

Each utility lives in its own repository and is developed, versioned, and released
there. This repository pins a known commit of each one and runs every utility's
unit tests on each push.

## Contents

- [Utilities](#utilities)
- [Getting started](#getting-started)
- [Running the tests](#running-the-tests)
- [Updating utilities](#updating-utilities)
- [Adding a new utility](#adding-a-new-utility)
- [Continuous integration](#continuous-integration)

## Utilities

The **Latest tag** column is read live from each utility's repository.
"no tags found" means the utility has not cut a tagged release yet.

### Base classes

| Utility | Hardware / purpose | Latest tag | Last commit |
| --- | --- | --- | --- |
| [hardware_device_base](https://github.com/COO-Utilities/hardware_device_base) | Base and template classes shared by the device drivers | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/hardware_device_base?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/hardware_device_base?label=) |

### Motion control

| Utility | Hardware / purpose | Latest tag | Last commit |
| --- | --- | --- | --- |
| [galil](https://github.com/COO-Utilities/galil) | Galil DMC-30000 series and DMC-1846 controllers | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/galil?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/galil?label=) |
| [newport](https://github.com/COO-Utilities/newport) | Newport SMC100PP stage controller, Oriel Cornerstone 260 monochromator | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/newport?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/newport?label=) |
| [pi](https://github.com/COO-Utilities/pi) | PI C-863 and C-663 motion controllers | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/pi?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/pi?label=) |
| [standa](https://github.com/COO-Utilities/standa) | Standa 8SMC5 controllers | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/standa?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/standa?label=) |
| [thorlabs](https://github.com/COO-Utilities/thorlabs) | Thorlabs FW102C filter wheel, PPC102 piezo controller | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/thorlabs?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/thorlabs?label=) |
| [xeryon](https://github.com/COO-Utilities/xeryon) | Xeryon precision stages | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/xeryon?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/xeryon?label=) |

### Optics, light sources & shutters

| Utility | Hardware / purpose | Latest tag | Last commit |
| --- | --- | --- | --- |
| [bmc_dm](https://github.com/COO-Utilities/bmc_dm) | BMC deformable mirrors | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/bmc_dm?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/bmc_dm?label=) |
| [bonn_shutter](https://github.com/COO-Utilities/bonn_shutter) | Bonn shutter mechanism (Python, C, C++) | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/bonn_shutter?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/bonn_shutter?label=) |
| [hispec-fiber-switcher](https://github.com/COO-Utilities/hispec-fiber-switcher) | HISPEC fiber-optic port switcher PLC | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/hispec-fiber-switcher?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/hispec-fiber-switcher?label=) |
| [lightel](https://github.com/COO-Utilities/lightel) | Lightel DI-2000 digital inspector | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/lightel?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/lightel?label=) |
| [ozoptics](https://github.com/COO-Utilities/ozoptics) | OZ Optics DD-100-MC / DD-600-MC attenuators | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/ozoptics?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/ozoptics?label=) |
| [schott](https://github.com/COO-Utilities/schott) | SCHOTT ColdVision CV-LS light source | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/schott?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/schott?label=) |

### Cameras

| Utility | Hardware / purpose | Latest tag | Last commit |
| --- | --- | --- | --- |
| [libby-camerad](https://github.com/COO-Utilities/libby-camerad) | Libby daemon service for camerad cameras | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/libby-camerad?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/libby-camerad?label=) |
| [nuvu](https://github.com/COO-Utilities/nuvu) | Nuvu EMCCD cameras (Nuvu SDK / Camera Link) | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/nuvu?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/nuvu?label=) |
| [pycamerad](https://github.com/COO-Utilities/pycamerad) | Typed Python access to a camerad camera | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/pycamerad?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/pycamerad?label=) |

### Temperature & cryogenics

| Utility | Hardware / purpose | Latest tag | Last commit |
| --- | --- | --- | --- |
| [lakeshore](https://github.com/COO-Utilities/lakeshore) | Lake Shore 224 & 336 temperature controllers | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/lakeshore?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/lakeshore?label=) |
| [lihan](https://github.com/COO-Utilities/lihan) | Lihan TC4382 cryocooler controller | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/lihan?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/lihan?label=) |
| [srs](https://github.com/COO-Utilities/srs) | Stanford Research Systems PTC10 temperature controller | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/srs?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/srs?label=) |
| [sunpower](https://github.com/COO-Utilities/sunpower) | Sunpower cryocoolers | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/sunpower?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/sunpower?label=) |

### Vacuum & pressure

| Utility | Hardware / purpose | Latest tag | Last commit |
| --- | --- | --- | --- |
| [gammavac](https://github.com/COO-Utilities/gammavac) | Gamma Vacuum SPCe ion pump controller | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/gammavac?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/gammavac?label=) |
| [inficon](https://github.com/COO-Utilities/inficon) | INFICON VGC501 / VGC502 gauge controllers | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/inficon?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/inficon?label=) |
| [pfeiffer](https://github.com/COO-Utilities/pfeiffer) | Pfeiffer pressure gauges (e.g. MPT200) | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/pfeiffer?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/pfeiffer?label=) |

### Power & environment

| Utility | Hardware / purpose | Latest tag | Last commit |
| --- | --- | --- | --- |
| [onewire](https://github.com/COO-Utilities/onewire) | EDS OW-SERVER with OW-ENV environmental sensors | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/onewire?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/onewire?label=) |
| [pdu](https://github.com/COO-Utilities/pdu) | Eaton EMAT, DLI DC3 and WTI NPS PDUs; APC UPS (SNMP) | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/pdu?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/pdu?label=) |

### Telemetry

| Utility | Hardware / purpose | Latest tag | Last commit |
| --- | --- | --- | --- |
| [logtel](https://github.com/COO-Utilities/logtel) | Logs telemetry to InfluxDB | ![tag](https://img.shields.io/github/v/tag/COO-Utilities/logtel?sort=semver&label=) | ![commit](https://img.shields.io/github/last-commit/COO-Utilities/logtel?label=) |

## Getting started

Clone with all submodules:

```bash
git clone --recurse-submodules git@github.com:COO-Utilities/utils.git
cd utils
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

Most utilities are installable Python packages. Install one into your environment
(`nuvu` keeps its package under `python/`):

```bash
pip install -e lakeshore
pip install -e nuvu/python
```

Many drivers subclass the classes in `hardware_device_base`, so install it first
if a utility's `requirements.txt` or `pyproject.toml` asks for it.

## Running the tests

CI tests each utility from its own root, the same way it is tested in its own
repository. Running them all together from the top level is not supported: one
repository's directory can shadow another's installed package of the same name
(for example `hardware_device_base`).

Test a single utility:

```bash
cd lakeshore
pytest
```

Test every utility, as CI does:

```bash
python -m venv .venv && source .venv/bin/activate
pip install pytest
git submodule foreach --recursive '
  if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
  if [ -f pyproject.toml ]; then pip install -e .; elif [ -f python/pyproject.toml ]; then pip install -e ./python; fi
'
for path in $(git config --file .gitmodules --get-regexp '\.path$' | awk '{print $2}'); do
  (cd "$path" && pytest) || echo "FAILED: $path"
done
```

## Updating utilities

This repository pins each submodule to a specific commit. To see the pinned commits:

```bash
git submodule status
```

To move every utility to the latest commit on its default branch:

```bash
git submodule update --remote --merge
git add -A && git commit -m "Bump utilities"
```

To move a single utility, or pin it to a release tag:

```bash
cd lakeshore
git fetch --tags
git checkout vX.Y.Z   # or: git pull origin main
cd ..
git add lakeshore && git commit -m "Pin lakeshore to vX.Y.Z"
```

## Adding a new utility

1. Create the utility's repository under the [COO-Utilities](https://github.com/COO-Utilities) organization,
   with a `pyproject.toml` (at the root or in `python/`) and a pytest test suite.
2. Add it as a submodule:

   ```bash
   git submodule add https://github.com/COO-Utilities/<name> <name>
   ```

3. Add a row for it to the matching table in this README.
4. Open a pull request. The **Test all** workflow picks the new submodule up
   automatically from `.gitmodules`.

### Tagging a release

Releases are tagged in each utility's own repository with
[semantic versioning](https://semver.org/), e.g.:

```bash
git tag -a v0.1.0 -m "v0.1.0"
git push origin v0.1.0
```

The **Latest tag** badges above update on their own once a tag is pushed.

## Continuous integration

| Workflow | Trigger | What it does |
| --- | --- | --- |
| [Test all](.github/workflows/test_all.yml) | every push | Checks out all submodules, installs each one, and runs `pytest` in each submodule's root on Python 3.12. Fails if any utility's tests fail; a utility with no tests collected does not fail the run. |
| [Pylint](.github/workflows/pylint.yml) | every push | Lints the Python files tracked by this repository on Python 3.10–3.14 and fails below a score of 7.0/10. |

To find which utility failed, open the failed **Test all** run: each utility's
output is in its own collapsible group, and failures are listed as annotations.
