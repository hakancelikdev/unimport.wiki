It's possible to configure **unimport** from `pyproject.toml` or `setup.cfg` files if
you have.

If you want to use `pyproject.toml` to configure, you must to install it. Try this;
`pip install toml==0.10.0`

- `exclude` file exclude pattern.
- `include` file include pattern.

For example:

**pyproject.toml**

```ini
[tool.unimport]
exclude = '(__init__.py)|env'
include = 'my_project'
```

**setup.cfg**

```ini
[unimport]
exclude = (__init__.py)|env
include = my_project
```
