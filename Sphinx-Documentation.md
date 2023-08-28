# Prerequisites

Currently the easiest way to get the required documentation files is to use `Pipenv`

This can be installed using `pip` (`sudo apt install python3-pip`)

```
python3 -m pip install --user pipenv
```

This will install pipenv to the local user, usually at `$HOME/.local/bin/pipenv`.

Once `pipenv` is installed you can install the required libraries:

```
cd docs
pipenv install
```

If you get an error for python version you can probably edit `docs/Pipfile` and change:

```
[requires]
python_version = "3.10"
```

To:

```
[requires]
python_version = "3"
```

## Alternatively

Install the packages some other way such as user local with pip:

```
python3 -m pip install --user sphinx==5.3.0 pydata-sphinx-theme==0.11.0
```

Then you can just use `make` instead of `pipenv run make`

Check Pipfile for correct versions

# Compiling the documentation

Compiling is handled through the makefile, you will usually want to build the `html` documentation:

```
pipenv run make html
```

This will take a minute or two the first time you run it.

# Viewing docs

After running `make html` you should have a folder `<goma path>/docs/docs/html` which contains the generated documentation

You can view your documentation by opening `docs/html/index.html` with a webbrowser, firefox should work from the command line in linux:

```
firefox <goma path>/docs/docs/html/index.html
```

Or you can try using `xdg-open`

```
xdg-open <goma path>/docs/docs/html/index.html
```

# Updating documentation

Goma documentation is generated using [https://www.sphinx-doc.org/en/master/](https://www.sphinx-doc.org/en/master/) 

We use [restructuredText](https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html) to describe our documentation.

The most useful notes will be on:

- sections (For headings): [https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html#sections](https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html#sections)
- definition lists (For card options): https://docutils.sourceforge.io/docs/user/rst/quickref.html#definition-lists
- literal blocks (For card examples): https://docutils.sourceforge.io/docs/user/rst/quickref.html#literal-blocks
- formatting math: [https://www.sphinx-doc.org/en/master/usage/restructuredtext/directives.html#math](https://www.sphinx-doc.org/en/master/usage/restructuredtext/directives.html#math)

Once documentation is updated, create a fork of Goma if you haven't already: 

[https://github.com/goma/goma/fork](https://github.com/goma/goma/fork)

[Working with forks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks)

Upload to a branch on your fork and follow:

[Creating a pull request from a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)

[Proposing changes](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests)

