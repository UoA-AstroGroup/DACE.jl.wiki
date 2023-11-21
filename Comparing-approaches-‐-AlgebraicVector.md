# Julia interface to AlgebraicVector

## CxxWrap.jl approach

CxxWrap support template (parametric) types: https://github.com/JuliaInterop/CxxWrap.jl#template-parametric-types

```cpp
    // adding AlgebraicVector
    mod.add_type<jlcxx::Parametric<jlcxx::TypeVar<1>>>("AlgebraicVector")
            .apply<AlgebraicVector<DA>, AlgebraicVector<double>>([](auto wrapped) {  // explicitly list all possible template types
        typedef typename decltype(wrapped)::type WrappedT;
        typedef typename WrappedT::value_type ScalarT;  // AlgebraicVector inherits from std::vector which sets value_type

        wrapped.template constructor<const size_t>();

        wrapped.method("sqr", [](const WrappedT& avec) { return avec.sqr(); });

        // add methods to Base
        wrapped.module().set_override_module(jl_base_module);
        // TODO: add show instead of print(ln)
        wrapped.module().method("print", [](const WrappedT& avec) { std::cout << avec; });
        wrapped.module().method("println", [](const WrappedT& avec) { std::cout << avec; });
        // implementing the indexing interface
        wrapped.module().method("getindex", [](const WrappedT& avec, const int i) { return avec[i-1]; });
        wrapped.module().method("setindex!", [](WrappedT& avec, const ScalarT& v, const int i) { avec[i-1] = v; });
        wrapped.module().method("firstindex", [](const WrappedT& avec) { return 1; });  // TODO: do we want to index from 1?
        wrapped.module().method("lastindex", [](const WrappedT& avec) { return avec.size(); });  // TODO: do we want to index from 1?
        // maths functions
        wrapped.module().method("sin", [](const WrappedT& avec) { return sin(avec); });
        wrapped.module().method("cos", [](const WrappedT& avec) { return cos(avec); });
        wrapped.module().method("tan", [](const WrappedT& avec) { return tan(avec); });
        // operators
        // TODO: ...
        // stop adding methods to base
        wrapped.module().unset_override_module();
    });

    // gradient of DA, returns AlgebraicVector
    mod.method("gradient", [](const DA& da)->AlgebraicVector<DA> { return da.gradient(); });
```

Notes:
* need to explicitly list all template types, here we specify `DA` and `double`
* implement [indexing interface](https://docs.julialang.org/en/v1/manual/interfaces/#Indexing) so in julia you can access elements of the vector using `[]`
* could instead implement [array interface](https://docs.julialang.org/en/v1/manual/interfaces/#man-interface-array) so that `AlgebraicVector` behaves like a Julia array