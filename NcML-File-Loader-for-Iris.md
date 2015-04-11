This page describes an experimental NcML file format handler for the python-based <a href="http://scitools.org.uk/iris/docs/latest/index.html">Iris</a> scientific data analysis package.

The NetCDF Markup Language (<a href="http://www.unidata.ucar.edu/software/thredds/current/netcdf-java/ncml/">NcML</a>) defines a mechanism for combining data distributed across multiple
input files (or URL sources). Iris already supports a number of NcML-like  features; for example, the way in which Iris can aggregate data from several input files into a single cubelist is comparable to NcML's `union` feature.

In my <a href="https://github.com/rockdoc/iris">Github space</a> you can find an experimental NcML file loader for Iris which supports many of the additional capabilities specified in the NcML standard.

To try out the NcML file loader, create a new git remote pointing at URL git://github.com:rockdoc/iris.git, then check out the branch named `ncml-two` from this new remote repository. Here's how to do that:

    git remote add rockdoc git://github.com:rockdoc/iris.git
    git fetch rockdoc
    git branch -r
    git checkout rockdoc/ncml-two

The NcML loader should be able to deal with simple aggregation tasks along the lines of those described in the <a href="http://www.unidata.ucar.edu/software/thredds/current/netcdf-java/ncml/Tutorial.html">NcML tutorial</a>. Your mileage may vary, however.