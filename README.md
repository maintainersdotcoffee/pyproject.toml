# pyproject.toml

Add a [Maintainers Coffee](https://maintainers.coffee) link to the [`[project.urls]`](https://packaging.python.org/en/latest/specifications/declaring-project-metadata/#urls) table in your `pyproject.toml`. It gives people a way to send you coffee instead of a cash donation.

**Requirements**:

- Connect GitHub and add shipping details to an [account](https://maintainers.coffee/account) on Maintainers Coffee.
- Keep existing funding links. If a funding link exists, use `"Send me coffee"` as the key for your Coffee link.
- Add the entry below to `[project.urls]` in `pyproject.toml`, replacing `username` with your connected GitHub username. If the table already exists, add only the new line:

```toml
[project.urls]
Funding = "https://maintainers.coffee/github/username"
```
