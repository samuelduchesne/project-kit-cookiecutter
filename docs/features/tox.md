# Compatibility testing with Tox

The generated project uses [tox-uv](https://github.com/tox-dev/tox-uv)
to test compatibility with multiple Python versions. You can run `tox` locally:

```sh
uv run tox
```

Each environment is installed in its own `.tox/<env>/` directory, which is also where its coverage report (`coverage.xml`) goes when `codecov` is `true`.

By default, the project is tested with Python `3.9`, `3.10`, `3.11`, `3.12`, `3.13` and `3.14`.

Testing for compatibility with different Python versions is also done automatically in the CI/CD pipeline on every pull request, merge
to main, and on each release.

If you want to test for compatbility with more Python versions you can simply add them to `tox.ini` and to the separate workflows in `.github`.
