## How to get download stats for GitHub release artifacts

```sh
export GH_TOKEN=...
gh api \
        -H "Accept: application/vnd.github+json" \
        -H "X-GitHub-Api-Version: 2022-11-28" \
        /repos/project-pareto/project-pareto/releases \
        > project-pareto.json
```

```py
import json
from pathlib import Path


def main():
    releases = json.loads(Path("project-pareto.json").read_text())
    out = []
    for rel in releases:
        if rel["prerelease"]: continue
        stats = {
            "tag": rel["tag_name"],
            "assets": []
        }
        out.append(stats)
        for asset in rel["assets"]:
            name = asset["name"]
            if (ext := Path(name).suffix) not in [".exe", ".dmg"]:
                continue
            stats["assets"].append(
                {
                    "name": name,
                    "download_count": asset["download_count"],
                }
            )
    print(json.dumps(out, indent=4))


if __name__ == '__main__':
    main()
```

```json
[
    {
        "tag": "0.9.0",
        "assets": [
            {
                "name": "ParetoUI-23.12.06-arm64.dmg",
                "download_count": 13
            },
            {
                "name": "ParetoUI-23.12.06-win64-portable.exe",
                "download_count": 14
            },
            {
                "name": "ParetoUI-23.12.06-win64.exe",
                "download_count": 45
            },
            {
                "name": "ParetoUI-24.01.24-arm64.dmg",
                "download_count": 8
            },
            {
                "name": "ParetoUI-24.01.24-win64-portable.exe",
                "download_count": 11
            },
            {
                "name": "ParetoUI-24.01.24-win64.exe",
                "download_count": 36
            }
        ]
    },
    {
        "tag": "0.8.0",
        "assets": [
            {
                "name": "ParetoUI-0.8.0-arm64.dmg",
                "download_count": 15
            },
            {
                "name": "ParetoUI-0.8.0-win64.exe",
                "download_count": 51
            }
        ]
    },
    {
        "tag": "0.7.0",
        "assets": [
            {
                "name": "ParetoUI-0.7.0-arm64.dmg",
                "download_count": 3
            },
            {
                "name": "ParetoUI-0.7.0-win64.exe",
                "download_count": 24
            }
        ]
    },
    {
        "tag": "0.6.0",
        "assets": [
            {
                "name": "ParetoUI-0.6.0-arm64.dmg",
                "download_count": 2
            },
            {
                "name": "ParetoUI-0.6.0-win64.exe",
                "download_count": 49
            }
        ]
    },
    {
        "tag": "0.5.0",
        "assets": [
            {
                "name": "Pareto-UI_0.5.0_arm64.dmg",
                "download_count": 8
            },
            {
                "name": "Pareto-UI_0.5.0_win64.exe",
                "download_count": 26
            }
        ]
    },
    {
        "tag": "0.3.0",
        "assets": []
    },
    {
        "tag": "0.2.0",
        "assets": []
    }
]
```

### Looks like this page does it all:

https://tooomm.github.io/github-release-stats/