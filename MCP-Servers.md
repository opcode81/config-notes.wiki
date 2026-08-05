# GitHub

Generate token [here](https://github.com/settings/personal-access-tokens). 
  * When generating the taken, take care to select the proper "**resource owner**". Only repos of that owner can be worked with!
  * Grant the appropriate set of rights. Important ones:
     - Contents (i.e. code)
     - Issues
     - Pull requests
     - Actions (CI)

Then:

        "github": {
              "command": "npx",
              "args": ["-y", "@modelcontextprotocol/server-github"],
              "env": {
                "GITHUB_PERSONAL_ACCESS_TOKEN": "github_pat_..."
              }
            }