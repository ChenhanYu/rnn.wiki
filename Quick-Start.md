Here I will show you how to quickly embed GSKNN in your C/C++ application.
There is a complete example in **test_dgsrnn_stl.cpp**, and here I only illustrate
what parameters you should pass to **dgsrnn()** to make it work.

`void dgsrnn(
    int    m,
    int    n,
    int    k,
    int    r,
    double *XA,
    double *XA2,
    int    *alpha,
    double *XB,
    double *XB2,
    int    *beta,
    double *D,
    int    *I
    );`