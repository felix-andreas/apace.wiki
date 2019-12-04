### MANIFEST.in
Adding & removing files to & from the source distribution is done by writing a MANIFEST.in file at the project root. [(more)](https://packaging.python.org/guides/using-manifest-in/)

Creating the MANIFEST.in can be automated with [`check-manifest`](https://github.com/mgedmin/check-manifest):

```bash
pip install check-manifest
check-manifest --create
git add MANIFEST.in
```