# texnotes-app.github.io

Publishes the web version of [TeXnotes](https://github.com/klepo0/TeXnotes) at
https://texnotes-app.github.io/.

The [Publish TeXnotes](.github/workflows/publish.yml) workflow checks TeXnotes
`main` every hour and, when it has changed and TeXnotes CI (including the
web end-to-end tests) has passed on that commit, builds the web version
(`npm run build:web` in `app/`) and deploys it to GitHub Pages. The published
commit is at https://texnotes-app.github.io/commit.txt. To publish by hand, run
the workflow from the Actions tab (tick "force" to republish the same commit; CI must still have passed).

The app's code lives in klepo0/TeXnotes; this repository holds only the
workflow.
