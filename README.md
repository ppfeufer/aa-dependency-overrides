# AA Dependency Overrides

[![Version](https://img.shields.io/pypi/v/aa-dependency-overrides?label=release)](https://pypi.org/project/aa-dependency-overrides/)
[![License](https://img.shields.io/github/license/ppfeufer/aa-dependency-overrides)](https://github.com/ppfeufer/aa-dependency-overrides/blob/master/LICENSE)
[![Python](https://img.shields.io/pypi/pyversions/aa-dependency-overrides)](https://pypi.org/project/aa-dependency-overrides/)
![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white)
[![pre-commit.ci status](https://results.pre-commit.ci/badge/github/ppfeufer/aa-dependency-overrides/master.svg)](https://results.pre-commit.ci/latest/github/ppfeufer/aa-dependency-overrides/master)
[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg)](https://github.com/ppfeufer/aa-dependency-overrides/blob/master/CODE_OF_CONDUCT.md)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/N4N8CL1BY)

Dependency overrides for Alliance Auth, if they are needed.

______________________________________________________________________

<!-- mdformat-toc start --slug=gitlab --maxlevel=6 --minlevel=2 -->

- [Requirements](#requirements)
- [Installation](#installation)
- [Changelog](#changelog)
  - [0.11.0 - 2026-09-30](#0110-2026-09-30)
    - [Changed](#changed)

<!-- mdformat-toc end -->

______________________________________________________________________

<!-- requirements:generated:start -->

## Requirements<a name="requirements"></a>

> [!NOTE]
>
> All requirements except Python are installed or updated automatically if needed.
>
> If the required Alliance Auth version is higher than your installed version, update Alliance Auth manually first to prevent issues.

| Requirement                                             | Version constraint | Comment                                                                                                                     |
| ------------------------------------------------------- | ------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| Python                                                  | `>=3.11,<3.15`     |                                                                                                                             |
| [Alliance Auth](https://pypi.org/project/allianceauth/) | `>=4.11`           | Limit bcrypt to below 5.x                                                                                                   |
| [Celery](https://pypi.org/project/celery/)              | `!=5.6.1`          | Exclude Celery v5.6.1 due to [this](https://discord.com/channels/399006117012832262/588572778366500864/1455519030839607380) |
| [Django ESI](https://pypi.org/project/django-esi/)      | `>=9.10.1`         | Limit aiopenapi3 to below 0.11.0, [see here](https://gitlab.com/allianceauth/django-esi/-/work_items/66)                    |

<!-- requirements:generated:end -->

## Installation<a name="installation"></a>

```shell
pip install aa-dependency-overrides==0.11.0
```

Restart supervisor.

<!-- changelog:generated:start -->

## Changelog<a name="changelog"></a>

### [0.11.0](https://github.com/ppfeufer/aa-dependency-overrides/compare/v0.10.0...v0.11.0) - 2026-09-30<a name="0110-2026-09-30"></a>

#### Changed<a name="changed"></a>

- Version limit of `aiopenapi3` replaced by minimum version of `django-esi` to deal with the breaking `aiopenapi3` issue in version 0.11.0 - https://gitlab.com/allianceauth/django-esi/-/work_items/66

See the [full changelog](https://github.com/ppfeufer/aa-dependency-overrides/blob/master/CHANGELOG.md).

<!-- changelog:generated:end -->
