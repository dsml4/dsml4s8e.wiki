Creating a Source Distribution
https://docs.python.org/3/distutils/sourcedist.html
 ````bash
# Creating a Source Distribution 
poetry build
# install packages
# dev mode
pip install --editable .
# update /opt/conda/lib/python3.10/site-packages
pip install . -U
# Uploading to PyPI
poetry publish
# twine upload dist/*
````
