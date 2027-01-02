<div align="center">
	<img height="100" src="docs/assets/images/omni.png" alt="Omni logo" />
	<h1>Omni Documentation</h1>
	<img src=".github/docs/divider.png" alt="" />
</div>

The documentation of Omni, an open-source fitness and nutrition tracker. Read it at [joinomni.github.io/documentation](https://joinomni.github.io/documentation/).

## 🚀 Getting Started

Built with [Zensical](https://zensical.org). Requires Python 3.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
zensical serve
```

The pages are in `docs/`. A new page also has to be added to `nav` in `zensical.toml`.

Every push to `main` publishes the site on GitHub Pages.
