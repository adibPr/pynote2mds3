# pynote2mds3

[pynote2mds3](https://github.com/adibPr/pynote2mds3) is a script to convert a python notebook into a markdown, but with local image and generated image being uploaded to S3. The original goal is to use jupyter notebook as a tool to writing my blog, where the notebook is converted to markdown and the images are hosted on S3.

## Installation

The package provides a `pynote2mds3` command line entry point. Install it with one of the following:

- Using [uv](https://docs.astral.sh/uv/) (recommended):
  ```
  uv tool install .
  ```
- Using [pipx](https://pipx.pypa.io/):
  ```
  pipx install .
  ```
- Using pip in an existing environment:
  ```
  pip install .
  ```

For development from a clone, run `uv sync`, then use `uv run pynote2mds3` or `.venv/bin/pynote2mds3`.

## Usage

First, you need to create a configuration file. It just a .ini file with your AWS or other S3 compatible access information. You can find the example configuration on `config.ini.sample`. Put this file in `~/.config/pynote2mds3/config.ini`. Then you are ready to go.

To convert a notebook, run `pynote2mds3 notes.ipynb`.
Check the `pynote2mds3 --help` for more information.

If your S3 endpoint uses a private/self-signed CA (e.g. self-hosted Garage, MinIO with Caddy), add `ca_bundle: /path/to/ca-certificates.crt` under `[credentials]` in the config file, or set the `AWS_CA_BUNDLE` environment variable.

By default, image links in the generated markdown use `https://{bucket}.{endpoint host}/...`. If your public image URL uses a different host, set `public_url` under `[credentials]`, using `{bucket}` as the bucket placeholder:

```ini
public_url: https://{bucket}.example.com
```

## License
[MIT](https://choosealicense.com/licenses/mit/)
