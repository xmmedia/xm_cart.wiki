Adding the XM Cart to an existing Kohana/CL4/XM project/site:

1. Add the module and docroot module as git submodules:

```bash
#!/bin/bash
# add the submodules
git submodule add git@github.com:xmmedia/xm_cart.git modules/xm_cart
git submodule add git@github.com:xmmedia/xm_cart_docroot.git html/xm_cart
git submodule init

# checkout the kohana_v3.3/master branch
echo "-- submodule init & update" &&
git submodule init && git submodule update &&
echo "-- module > XM Cart" &&
cd modules/xm_cart && git checkout master && git pull && git checkout kohana_v3.3/master &&
echo "-- module > XM Cart Docroot" &&
cd ../../html/xm_cart && git checkout master && git pull && git checkout kohana_v3.3/master &&
cd ../..
```