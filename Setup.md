If you are contributing, you probably ought to test your changes in dev. Many modern Linuxes have Python 3 as the default (as they should), and that can cause a few problems. Here are some setup tips to make sure your development environment works:

## GAE Options
### Install GAE Globally

You can install GAE globally. Download [here](https://cloud.google.com/sdk/docs/). There is an Arch AUR package [here](https://aur.archlinux.org/packages/google-cloud-sdk/) which is ok, I guess.

The **most important thing** is that the two scripts `dev_appserver.py` and `appcfg.py` are in your `PATH`. The Arch package puts `dev_appserver.py` in your path (by symlinking it into `/usr/bin`), but doesn't do that for `appcfg.py`. So you can easily address this by doing:

    $ sudo ln -s /opt/google-cloud-sdk/platform/google_appengine/appcfg.py /usr/bin/appcfg.py

### Use Local GAE

The makefile downloads a GAE package that you can (?) use as well, I guess.  In that case, you need to add `/path/to/love/google_appengine` to your `PATH` whenever you're working on it. Kinda a hassle but if that works better for you, do it.

## Tox on Python3 is Fine

You need tox in order to work. You probably have a distro package based on Python3 which gives you tox, while the distro package for Python2 is tox2. This is okay, because both versions are going to create Python2 virtualenvs for testing, so there's no need to worry about using the Python 2 version :)