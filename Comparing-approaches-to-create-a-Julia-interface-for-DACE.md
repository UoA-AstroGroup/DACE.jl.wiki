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

Another example is converting the `DA::toString` function from C++ to Julia. This is the C++ code:

```cpp
std::string DA::toString() const{
/*!  Convert DA object to string.
    \return A string.
   \throw DACE::DACEException
 */
    // initialize 2D char array
    unsigned int nstr = daceGetMaxMonomials() + 2;
    char *ss = new char[nstr*DACE_STRLEN];

    // call dacewrite
    daceWrite( m_index, ss, nstr );

    // copy from char array to string
    std::string s;
    for(unsigned int i=0; i<(unsigned int)nstr; i++){
        ss[(i+1)*DACE_STRLEN-1] = '\0'; // should already be done by the Fortran code but just to be sure terminate string
        s.append(&ss[i*DACE_STRLEN]);
        s.append(1,'\n');
    }

    // delete 2D char array
    delete[] ss;

    if(daceGetError()) DACEException();

    return s;
}
```

and the following is the Julia code to implement the same functionality:

```julia
"""
    tostring(da::DA)

Convert DA object to string.
"""
function tostring(da::DA)
    # initialise 2d char array
    nstr = getmaxmonomials() + 2
    nstrout = Ref{Cuint}()
    ss = Vector{UInt8}(undef, nstr * DACE_STRLEN)

    # call dacewrite
    ccall((:daceWrite, libdace), Cvoid, (Ref{Variable}, Ref{UInt8}, Ref{Cuint}), da.index, ss, nstrout)
    exitondaceerror("Error: call to daceWrite failed")

    # construct string from array
    s = ""
    for i in 1:nstrout[]
        lower = (i - 1) * DACE_STRLEN + 1
        upper = i * DACE_STRLEN
        tmps = unsafe_string(pointer(ss[lower:upper]))
        s = s * tmps * "\n"
    end

    return s
end
```

Note it is important to match the types for the Julia `ccall` calls, e.g. instead of passing `char *` in the C++ code we have to pass a `Ref{UInt8}` from Julia.