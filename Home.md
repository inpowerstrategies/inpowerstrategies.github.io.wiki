# Publishing to Github Pages

Since this repository is name `inpowerstragies.github.io`, I don't need to specify the repository when navigating to `https://inpowerstrategies.github.io`!

But the website is hosted from the `master` branch and not the `gh-pages` branch - an easy approach is to use a `develop` branch instead.

```bash
npm install -g angular-cli-ghpages
ng build --prod --base-href "/"

# ngh -d ".\dist\inpowerstrategies.github.io\" -b master
# ngh -d "./dist/inpowerstrategies.github.io/" -b master
```

Despite what other workarounds suggest - don't include the Github URL or change the `angular.json` file otherwise the `index.html` will fail to find/request the correct URIs for its dependent files e.g. `script.js`