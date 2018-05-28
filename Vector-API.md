# Vector API (vector.h)
FYI, macro functions with ``_dzf`` are private scope. don't try to access them directly.

## vec_t(T) type.
```
struct {
  int size;
  int _cap;
  T *data;   // An array.
}
```
It makes a vector with type, ``T``.

## dzf_vec_new_with(_vecptr, _cap_sze) -> ret: void
- *_vecptr* : A pointer to the vector struct.  
- *_cap_sze* : Size of capacity.

Initialize a vector with ``_cap_sze`` size of array.

## dzf_vec_new(_vecptr) -> ret: void
- *_vecptr* : A pointer to the vector struct.

Initialize a vector with default size of capacity, 8 (``DFLT_VEC_CAP`` in the file).

## dzf_vec_free(_vecptr) -> ret: void
- *_vecptr* : A pointer to the vector struct.

Free allocated memory to the ``data`` member.

## dzf_vec_size(_vecptr) -> ret: int
- *_vecptr* : A pointer to the vector struct.

Return how many elements it has.

## dzf_vec_cap(_vecptr) -> ret: int
- *_vecptr* : A pointer to the vector struct.

Return capacity. It is used for expanding the space of the vector.