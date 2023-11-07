There are a number of ways to create a Julia interface to a C/C++ library, we have considered the following

- [ccall](https://docs.julialang.org/en/v1/manual/calling-c-and-fortran-code/)
- [CxxWrap.jl](https://github.com/JuliaInterop/CxxWrap.jl)
- [CXX.jl](https://github.com/JuliaInterop/Cxx.jl)
- [jluna](https://github.com/Clemapfel/jluna)

## ccall

Some points about this approach:

- uses the built-in [ccall](https://docs.julialang.org/en/v1/manual/calling-c-and-fortran-code/) functionality, no additional dependencies
- the interface is written entirely in Julia, no changes to the C++ library
- the required functionality present in the C++ interface will need to converted to Julia

### Started with the DA type

In C++ (using the default dynamic memory option) the underlying data structure defining a DA object is the `DACEDA` type (see https://github.com/dacelib/dace/blob/master/interfaces/cxx/include/dace/DA.h#L66), which is a struct:

```cpp
// Basic memory structure of a monomial
typedef struct dmonomial {
    double cc;
    unsigned int ii;
} monomial;
  
// A DACE variable
typedef struct dvariable {
    unsigned int len, max;
    struct dmonomial *mem;
} variable;

// Type of a DACE DA object
typedef variable DACEDA;
```

In Julia we need to create those types too, so we can pass them to the C library from Julia, e.g.

```julia
struct Monomial
    cc::Cdouble
    ii::Cuint
end

struct Variable
    len::Cuint
    max::Cuint
    mem::Ptr{Monomial}
end

mutable struct DA
    index::Ref{Variable}
    ...
end
```

Note: a mutable struct is used for the DA object because that allows us to add a finaliser to deallocate memory when it is garbage collected.

We can then create contructors for the DA object, such as the following Julia code

```julia
    @doc """
        DA()

    Create an empty DA object representing the constant zero function.
    """
    function DA()
        m_index = Ref{Variable}()
        ccall((:daceAllocateDA, libdace), Cvoid, (Ref{Variable}, Cuint), m_index, 0)
        exitondaceerror("Error: DA() failed")
        y = new(m_index)

        finalizer(y) do x
            ccall((:daceFreeDA, libdace), Cvoid, (Ref{Variable},), x.index)
            exitondaceerror("Error: Failed to free DA")
        end

        return y
    end
```

equivalent to the following C++ code

```cpp
DA::DA(){
/*! Create an empty DA object representing the constant zero function.
   \throw DACE::DACEException
 */
    daceAllocateDA(m_index, 0);
    if(daceGetError()) DACEException();
}

DA::~DA() throw(){
/*! Destroy a DA object and free the associated object in the DACE core.
 */
    daceFreeDA(m_index);

    // Never throw an exception from a destructor. Instead, we clear the error and ignore it. There is not much the user could do in this case anyway.
    if(daceGetError()) daceClearError();
}
```