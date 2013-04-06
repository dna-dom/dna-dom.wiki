To push out a new release:
1. Synch
    git pull
    git push
1. New version is the increment of the most recent version (ex: **v1.3** --> **v1.4**)
`git tag`
1. Verify code correctly states new version
`curl https://raw.github.com/dnajs/dna.js/current/dna.js | head -1`
1. Lay down new tags (_<VERSION>_ is of the form vMajor.Minor, such as **v1.4**)
`git tag -a _<VERSION>_ -m "GA release"`
`git tag -af current -m "Current stable release"`
`git remote`
`git push origin --tags`
1. Update version number on website
1. Prepare for next release by incrementing version number on first line of `dna.js`
`git diff`
`git push`
