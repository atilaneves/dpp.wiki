# Installation

## Ubuntu 16.04 or 18.04

You need to install a specific version of libclang for dpp. Once that's installed, Dub does the rest.

```
sudo apt-get install libclang-dev libclang-3.9-dev
dub fetch libclang
dub build libclang
dub test libclang
dub fetch dpp
dub build dpp
```

There will be a 'd++' binary in ~/.dub/packages/dpp-0.0.2/dpp/bin/. You
can create a symlink to a location in your path (e.g., ~/bin if you use
that directory). Otherwise you will have to include the full path to
invoke dpp.

# Libraries that have been successfully used with dpp

- The [GNU Scientific Library](https://www.gnu.org/software/gsl/) [[Examples]](https://github.com/bachmeil/dppexamples/tree/master/gsl)
- [Gretl](http://gretl.sourceforge.net/) [[Examples]](https://github.com/bachmeil/dppexamples/tree/master/gretl)
- [Octave mex files - may work with Matlab too](https://octave.org/doc/interpreter/Mex_002dFiles.html#Mex_002dFiles) [[Examples]](https://github.com/bachmeil/dppexamples/tree/master/mex)
- The [NLopt constrained nonlinear optimization library](https://nlopt.readthedocs.io/en/latest/) [[Examples]](https://github.com/bachmeil/dppexamples/tree/master/nlopt)
- [Julia](https://julialang.org/) [[Forum post]](https://forum.dlang.org/post/fplmjoiggnxyuvuxpafa@forum.dlang.org) [[Github repo]](https://github.com/kaleidicassociates/juliad)