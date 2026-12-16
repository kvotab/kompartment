# Kompartment

Compartment modelling in a browser tab. Draw the boxes, say what flows between
them, press Run: a system of ordinary differential equations is assembled from
what you drew, integrated by a stiff solver, and plotted.

**On the web:** <https://kvotab.se/kompartment.html>

This repository holds Kompartment on its own: the page `kompartment.html` and
its folder `kompartment/`, with the files of the site that they use, at the
same paths as in
[kvotab/kvotab.github.io](https://github.com/kvotab/kvotab.github.io), the
site's own repository. It is made from there by a script, so changes and issues
go there; each commit here names the commit it was made from. Its far-field
tests leave out their comparisons with FARF31's model, which is in the site's
repository.

## Running it

```sh
cd kompartment
python3 serve.py
```

and open <http://localhost:8080/>.
[kompartment/README.md](kompartment/README.md) says more: what is in the
folder, and how to run the tests.

## Licence

Kvot AB's code is under the MIT licence ([LICENSE](LICENSE)); the libraries,
fonts and data it uses keep their own, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
