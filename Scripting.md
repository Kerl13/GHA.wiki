

- `Bottle.py`  
  Used by `HooksHandler.py`.

- `FrontBot.py`  
  Listen to a `MultiProcessing.Queue` and print it on the given IRC channels.

- `GHA.py`  
  Main file

- `GitHubHooks.py` and `GitLabHooks.py`  
  Files that produce the human readable form of the hooks.
  You shouldn't modify the `handle` function, whose work is only to call other ones.
  The other functions are named after the hook they are supposed to handle.

- `HooksHandler.py`
  A [Bottle](http://bottlepy.org/docs/dev/index.html) web server that receives hooks
  and put them in a `MultiProcessing.Queue` for `GHA.py`.

- `ircbot.py` and `irclib.py`
  Used by `FrontBot.py`. These are the two main files of the
  [python-irclib](http://sourceforge.net/projects/python-irclib/files/) module that
  help to create an IRC bot.

- `URLShortener.py`
  This file just contains a simple `short` function, that return a short URL for the
  given URL. By default, uses [my short URL](http://niols.net/u/).