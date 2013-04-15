To push out a new release:

1. Minify

        http://closure-compiler.appspot.com/home
        // dna.min.js ~~ v0.2 (beta) ~~ dnajs.org/license.html

1. Synch

        $ git pull
        $ git push

1. Get new version number

        $ git tag

    Increment the last version listed to obtain the new version (example: **v1.3** --> **v1.4**)

1. Verify

        $ curl https://raw.github.com/dnajs/dna.js/current/dna.js | head -1

    Check that code correctly states the new version.

1. Lay down new tags

    Replace _[VERSION]_ below with the new version number (example: **v1.4**).  (And, use **Beta release** instead of **GA release** for now.)

        $ git tag -a [VERSION] -m "GA release"
        $ git tag -af current -m "Current stable release"
        $ git remote
        $ git push origin --tags

1. Update version number on website
1. Prepare for next release

    Increment the version number on first line of `dna.js` and snych with the repository.

        $ git diff
        $ git push
