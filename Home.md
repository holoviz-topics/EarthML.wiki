# Website building instructions

```
conda env create -f environment.yml
conda activate earthml
conda install -c pyviz nbsite sphinx_ioam_theme
conda install -c fiona  # nbsite affects GDAL! WHY??
cd doc
nbsite_nbpagebuild.py pyviz-topics earthml ../examples .
rm Carbon_Flux.rst  # Not ready for website building

sphinx-build -b html . ./_build/html
nbsite_fix_links.py _build/html

# To view:
cd _build/html; python -m http.server

# Transfer to gh-pages branch
#e.g

git rm -r *
rm -r *
cp -r ../../EarthML/doc/_build/html/* .
echo earthml.pyviz.org > CNAME
git add *  # DO NOT ADD .doctrees!
```