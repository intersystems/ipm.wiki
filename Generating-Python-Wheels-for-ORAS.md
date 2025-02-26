Staring at IPM v0.10, ORAS registries are supported. The core functionality of interacting with ORAS registries are implemented using the Python `oras` library, which is included with IPM as wheel files. To generate these wheels, follow these steps

1. Create and actviate a virtual environment (optional, but recommended to guarantee a clean slate)
```bash
python3 -m venv my-env-name
source my-env-name/bin/activate
```
2. Create a requirements.txt file containing the following content
```
oras==0.1.30
charset_normalizer<3
```
3. Run the following command to download the wheels into a `wheels/` folder
```bash
python3 -m pip download -r requirements.txt -d wheels
```
4. The generated wheel files will be downloaded to `wheels/` folder
5. Check that all wheels end with suffix `-py3-none-any.whl`, with the execption of `rpds-py`. Copy all wheels except the one for `rpds-py` to the IPM repo folder.
6. `rpds-py` is included in IPM via a pure python implementation `rpds.py` that will be copied to `<iris-root>/lib/python/` folder. When users install the real `rpds-py` package, it will be placed in `<iris-root>/mgr/python`, which supersedes this.

**Note: the wheel files shouldn't need to be updated with the exception of `certifi`, which includes a TLS root certificate**. The current certificate won't expire until 2028. If a user has the need to use TLS, they probably has access to pypi.org and can update the `certifi` easily. 