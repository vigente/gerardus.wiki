# Notes about reading vectors from Matlab into different types of C++ vector-like objects

(This section was spawned from this [email sent to the gerardus-user mailing list](https://groups.google.com/d/msg/gerardus-users/pLH0iR0H74o/rNC2Qr20_iMJ))

Our `MatlabImportFilter` can read vectors as input parameters directly from Matlab, and pass them to ITK without intermediate steps. For example, in the `itk::VotingBinaryIterativeHoleFillingImageFilter`

https://github.com/rcasero/gerardus/blob/master/matlab/ItkToolbox/ItkImFilter.cpp#L529

    // The variance for the discrete Gaussian kernel. Sets the
    // variance independently for each dimension. The default is 0.0
    // in each dimension (ITK)
    typename FilterType::ArrayType defVariance;
    defVariance.Fill(0.0);
    filter->SetVariance(matlabImport->
                     GetRowVectorArgument<typename FilterType::ArrayType::ValueType, 
                                             typename FilterType::ArrayType,
                                             VImageDimension>(2, "VAR", defVariance));

The method GetRowVectorArgument() is declared here

https://github.com/rcasero/gerardus/blob/master/matlab/MatlabImportFilter.h#L239

Because we may want to read Matlab vectors into very different classes, e.g. `itk::Size<Dimension>` vs. `CGAL::Direction_3<CGAL::Simple_cartesian<double> >`, the definition of this method relies heavily on the idea of a vector wrapper,

https://github.com/rcasero/gerardus/blob/master/matlab/MatlabImportFilter.hxx#L443

    VectorWrapper<VectorValueType, VectorType, mxLogical, VectorSize> paramWrap;

That is, we have a class VectorWrapper that provides a common interface from Matlab to different sorts of vectors. For the moment, by default we assume that the output vector is

https://github.com/rcasero/gerardus/blob/master/matlab/VectorWrapper.h#L75

    std::vector

but we have partial specialisations to deal with

https://github.com/rcasero/gerardus/blob/master/matlab/VectorWrapper.h#L118

    itk::Size<Dimension>
    itk::FixedArray<ValueType, Dimension>

https://github.com/rcasero/gerardus/blob/master/matlab/VectorWrapper.h#L250

    CGAL::Point_3<CGAL::Simple_cartesian<ValueType> >
    CGAL::Direction_3<CGAL::Simple_cartesian<ValueType> >

For ITK this already covers quite a bit of possibilities, because many types get reduced to the two above. For example, the `itk::BoxFilterType<...,...>::RadiusType` used in the Median filter is actually an `itk::FixedArray<double, Dimension>`.

https://github.com/rcasero/gerardus/blob/master/matlab/ItkToolbox/ItkImFilter.cpp#L816

# Integrating the Boost C++ libraries with Gerardus

These are notes of what we did to get the Boost libraries code into Gerardus.

1. Go to the Boost C++ Libraries and click on the current release link (1.53.0 at the time of this writing)
1. Download the tarball with the whole project, e.g. `boost_1_53_0.tar.bz2`
1. Extract `boost_1_53_0` to `gerardus/cpp/src/third-party`. This takes up 456M, which is too much to distribute with Gerardus
1. Change to the boost source code directory

        cd `gerardus/cpp/src/third-party/boost_1_53_0`
1. Delete documentation, tests and examples to reduce the size to 144M

        find . -name test | xargs rm -rf
        find . -name doc | xargs rm -rf
        find . -name examples | xargs rm -rf
        find . -name example | xargs rm -rf
1. Add and commit the boost source code to the gerardus repository

        cd ..
        svn add boost_1_53_0
        svn ci boost_1_53_0
