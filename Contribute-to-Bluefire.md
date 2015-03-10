**This wiki page is under construction**

## Voting for changes

You can vote and comment on the changes that will be made to the bluefire via [Trello](https://trello.com/b/tltmSctv/bluefire). This is currently the best feedback from you.

Trello markings:
- green - currently working on it
- orange - partially done, needs more time ( see in comments what's going on )
- red - first priority items, new version should have 0 of these
- blue - optimization or minor bug fixes needed


## Recommendation for testing

While trying to tweak or fix things inside Bluefire, you may need to do following things:

**Install dev tools:**
- `npm install` in your bluefire directory if you first downloaded with --production switch
- install [inotify-tools](https://github.com/rvoicilas/inotify-tools/wiki) package for your system (needed for wall.sh)
- `sudo npm install -g mocha` to get mocha testing framework

**Start it up:**
- any changes to bluefire will auto-start tests
```bash
./wall.sh
```

If you find this script too aggressive (you save a lot), just use:
```bash
npm test
```

## I found bug and fixed it, what to do now?

Please use issue tracking on github, pull requests or feel free to contact me with your bugs.