There are a number of ways to create a Julia interface to a C/C++ library, we have considered the following

- [ccall](https://docs.julialang.org/en/v1/manual/calling-c-and-fortran-code/)
- [CxxWrap.jl](https://github.com/JuliaInterop/CxxWrap.jl)
- [Cxx.jl](https://github.com/JuliaInterop/Cxx.jl)
- [jluna](https://github.com/Clemapfel/jluna)

## ccall

Some points about this approach:

- uses the built-in [ccall](https://docs.julialang.org/en/v1/manual/calling-c-and-fortran-code/) functionality, no additional dependencies
- the interface is written entirely in Julia, no changes to the C++ library
- the required functionality present in the C++ interface will need to converted to Julia

### Started with the DA type

In C++ (using the default dynamic memory option) the underlying data structure defining a DA object is the `DACEDA` type (see https://github.com/dacelib/dace/blob/master/interfaces/cxx/include/dace/DA.h#L66), which is a struct:

```cpp
class DACE_API DA
{
    private:
       DACEDA m_index;    //!< Index to the DA vector
    ...
}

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

An example of using this code (Tutorial 1

```julia
using DACE

# initialise DACE for 20th-order computations in 1 variable
DACE.init(20, 1)

# initialise x as DA
x = DACE.DA(1)

# compute y = sin(x)
y = sin(x)

# print x and y to screen
println("x")
print(x)
println("y = sin(x)")
print(y)
```

compared to the C++ version:

```cpp
#include <dace/dace.h>
#include <cmath>
#include <iostream>
#include <fstream>
#include <iomanip>

using namespace std;
using namespace DACE;

int main( void )
{
    DA::init( 20, 1 ); // initialize DACE for 20th-order computations in 1 variable
    
    DA x = DA(1); // initialize x as DA
    
    DA y = sin(x); // compute y = sin(x)
    
    // print x and y to screen
    cout << "x" << endl << x << endl;
    cout << "y = sin(x)" << endl << y;
}
```


## CxxWrap.jl

Some points about this approach:

- adds a dependency on [CxxWrap.jl](https://github.com/JuliaInterop/CxxWrap.jl)
- the interface is written mostly in C++, requiring adding code to the C++ library (but not changing any code that is already there)
- we need to define what functionality we want to be exported to Julia by adding code to the C++ library

### Started with the DA type

Working in this branch of my fork on the DACE repo: https://github.com/chrisdjscott/dace/tree/julia-interface

See the *interfaces/julia* directory. The only changes made outside this path were to the CMake build system to add an option `-DBUILD_JULIA` to enable or disable building the Julia interface.

The code to export the DA object to Julia is much simpler, the following code in the file *dace_julia.cxx* exports the DA type, its 3 contructors and the `toString` method to Julia:

```cpp
    // add the DA object
    mod.add_type<DA>("DA")
        .constructor<const double>()
        .constructor<const unsigned int, const double>()
        .constructor<const int, const double>()
        .method("toString", &DA::toString);
```

Minimal code is required in Julia to make use of the exported C++ library:

```julia
module DACE
    using CxxWrap

    @wrapmodule(() -> "interfaces/cxx/libdace.so", :define_julia_module)
end

# initialise DACE for 20th-order computations in 1 variable
DACE.init(10, 1)

# initialise x as DA
x = DACE.DA(1)

# compute y = sin(x)
y = sin(x)

# print x and y to screen
println("x")
print(x)
println("y = sin(x)")
print(y)
```

equivalent to C++ code here: https://github.com/dacelib/dace/blob/master/Tutorials/Tutorial1/Example1.cpp

```cpp
#include <dace/dace.h>
#include <cmath>
#include <iostream>
#include <fstream>
#include <iomanip>

using namespace std;
using namespace DACE;

int main( void )
{
    DA::init( 20, 1 ); // initialize DACE for 20th-order computations in 1 variable
    
    DA x = DA(1); // initialize x as DA
    
    DA y = sin(x); // compute y = sin(x)
    
    // print x and y to screen
    cout << "x" << endl << x << endl;
    cout << "y = sin(x)" << endl << y;
}
```

## Cxx.jl

Some points about this approach:

- adds a dependency on [Cxx.jl](https://github.com/JuliaInterop/Cxx.jl)
- only documented to work with old versions of Julia (1.1.x to 1.3.x)
- hardly any commits to github repo in last ~4 years
- didn't look any further

## jluna

Some points about this approach:

- adds a dependency on [jluna](https://github.com/Clemapfel/jluna)
- looks like it is meant to be used when the driver language is C++ (i.e. call Julia from C++ code)
- didn't look any further