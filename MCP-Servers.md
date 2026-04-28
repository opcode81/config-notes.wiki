# GitHub

Generate token [here](https://github.com/settings/personal-access-tokens). Then:

        "github": {
              "command": "npx",
              "args": ["-y", "@modelcontextprotocol/server-github"],
              "env": {
                "GITHUB_PERSONAL_ACCESS_TOKEN": "github_pat_..."
              }
            }