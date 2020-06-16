### Useful Links:

* [Development Procedure for JDAT Notebooks](https://github.com/spacetelescope/dat_pyinthesky/blob/master/jdat_notebooks/README.md)

* [Style Guide](https://github.com/spacetelescope/style-guides/blob/master/guides/jupyter-notebooks.md)

* [Where to Put Your Data](https://github.com/spacetelescope/style-guides/blob/master/guides/where-to-put-your-data.md#obtaining-static-box-links)

* If you need to download a zipped dataset and extract please use [Cami's Notebook](https://render.githubusercontent.com/view/ipynb?commit=47cd00670f0c0067dceb6636e1728ec39603ed3f&enc_url=68747470733a2f2f7261772e67697468756275736572636f6e74656e742e636f6d2f63616d6970616369666963692f6461745f7079696e746865736b792f343763643030363730663063303036376463656236363336653137323865633339363033656433662f6a6461745f6e6f7465626f6f6b732f6d6f732d7370656374726f73636f70792f4d4f53737065635f737630365f726576697365642e6970796e62&nwo=camipacifici%2Fdat_pyinthesky&path=jdat_notebooks%2Fmos-spectroscopy%2FMOSspec_sv06_revised.ipynb&repository_id=222813881&repository_type=Repository#Set-path-to-data-and-download-from-box-link) as an example. Look at the `Set path to data and download from box link` section for reference.


* Adding developer notes in notebook

```
*Developer Note:*
...
In [ ]: spec = Spectrum(np.linspace(a, b, 1000)*u.angstrom, some_complex_function(...))

Creating the spectrum above is a bit complicated, and it would improve the workflow if there was a single simple function that just did ``spec = simulate_jwst_spectrum(a, b)``

*Development:*
This has now been implemented as JWSTSimulator.make_spectrum(a, b, anotherparameterthatturnsouttobeimportant).  Can you try that and ensure it works here?
```