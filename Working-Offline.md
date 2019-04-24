# Working offline

Editing the site offline requires a web server for the links to resolve.  Without it, things like style sheets and JavaScript can (and most likely _will_) fail.  The easiest way to resolve this is to use a local web server.  Since many of us are using Python for general tooling anyway, use the integrated modules to serve the site using cmd on Windows, or a terminal on other platforms.  (This assumes Python is in your path.)

## Python 2

Navigate to the working directory (where the working copy of this repository is), then run:

```bash
python -m SimpleHTTPServer 8000
```

Then navigate to http://localhost:8000

## Python 3

Navigate to the working directory (where the working copy of this repository is), then run:

```bash
python -m http.server 8000
```

Then navigate to http://localhost:8000

(This may be `python3` if you are on Linux.)