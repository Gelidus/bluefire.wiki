**This wiki page is under construction**

## Voting for changes

You can vote and comment on the changes that will be made to the bluefire via [Trello](https://trello.com/b/tltmSctv/bluefire). This is currently the best feedback from you.

Trello markings:
- green - currently working on it
- orange - partially done, needs more time ( see in comments what's going on )
- red - first priority items, new version should have 0 of these
- blue - optimization or minor bug fixes needed


## Recommendation for testing

While trying to tweak Bluefire or fix things, please download following things:

- `npm install` in your bluefire directory if you first downloaded with --production switch
- install [inotify-tools](https://github.com/rvoicilas/inotify-tools/wiki) package for your system (needed for wall.sh)
- `sudo npm install -g mocha` to get mocha testing framework

After that, go to directory with _bluefire_ and start _wall.sh_ script. This script will watch for any changes done to the bluefire folder and run the tests at any change done. This way, you will know you haven't done any major damage to the framework.

## I found bug and fixed it for me, what to do now?

Please use issue tracking on github or feel free to contact me with your findings.