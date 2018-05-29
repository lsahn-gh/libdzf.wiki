# Vector API (vector.h)
Vector is a data structure that the space of it is automatically extended the size of it when there is no space for a ``value`` to be added.  
However, this is **type-unsafe** vector data structure. functions are implemented based on ``#define`` directive.  
You must always take care of the type, ``T``.

As I mentioned before, it extends automatically it when the condition is met. But the extended size of the vector would be ``_cap`` multiply by 2 for every extending as below,
```
8 (with DFLT_VEC_CAP)
16
32
64
128
256
...
```

Take a look at ``vector.h`` and ``main.c`` in examples for how-to.

#### To-do
- Implement ``_dzf_vec_priv_shrink``.

## vec_t(T) type.
```
struct {
  int size;
  int _cap;
  T *data;   // An array.
}
```
It makes a vector with type, ``T``.

## dzf_vec_new_with(_vecptr, int _cap_sze) -> ret: None
- *_vecptr* : A pointer to the vector struct.  
- *_cap_sze* : Size of capacity.

Initialize a vector with ``_cap_sze`` size of array.

## dzf_vec_new(_vecptr) -> ret: None
- *_vecptr* : A pointer to the vector struct.

Initialize a vector with default size of capacity, 8 (``DFLT_VEC_CAP`` in the file).

## dzf_vec_free(_vecptr) -> ret: None
- *_vecptr* : A pointer to the vector struct.

Free allocated memory to the ``data`` member.

## dzf_vec_size(_vecptr) -> ret: int
- *_vecptr* : A pointer to the vector struct.

Return how many elements it has.

## dzf_vec_cap(_vecptr) -> ret: int
- *_vecptr* : A pointer to the vector struct.

Return capacity.  
It is used for expanding the space of the vector.

## dzf_vec_at(_vecptr, int _idx) -> ret: T
- *_vecptr* : A pointer to the vector struct.
- *_idx* : Index of the vector.

It returns a data at ``_idx``.

## dzf_vec_set(_vecptr, int _idx, T value) -> ret: None
- *_vecptr* : A pointer to the vector struct.
- *_idx* : Index of the vector.
- *value* : A data with type ``T``.

Set new ``value`` at the ``_idx``.

## dzf_vec_add(_vecptr, T value) -> ret: None
- *_vecptr* : A pointer to the vector struct.
- *value* : A data with type ``T``.

Add the ``value`` at the end of the vector.  

## dzf_vec_rmv(_vecptr, int _idx) -> ret: None
- *_vecptr* : A pointer to the vector struct.
- *_idx* : Index of the vector.

Remove an element at the ``_idx``.  
It takes O(N) time for shifting after remove it.

## dzf_vec_foreach(_vecptr, _fptr, ...) -> ret:None
- *_vecptr* : A pointer to the vector struct.
- *_fptr* : A pointer to a function to be called.
- *...* : Arguments to be passed into the function.

Do something with the function through all elements.