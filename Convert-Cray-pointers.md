With Cray pointers there are generally 3 types of issues.

Some Cray pointers can be trivially replaced with F90 pointers.  But
the trivial cases have generally already been dealt with, leaving the
more subtle variety.


Consider the case of exchange/xgrid.F90:

```Fortran
   subroutine put_1_to_xgrid_order_1(d_addrs, x_addrs, xmap, isize, jsize, xsize, lsize)
   integer(LONG_KIND), dimension(:), intent(in) :: d_addrs
   integer(LONG_KIND), dimension(:), intent(in) :: x_addrs
   type (xmap_type),              intent(inout) :: xmap

   ...

   real, dimension(isize, jsize)   :: d
   real, dimension(xsize)          :: x
   pointer(ptr_d, d)
   pointer(ptr_x, x)

   ...
      ptr_x = x_addrs(1)
      ...`
         ptr_d = d_addrs(l)
```

Here, the interface is actually working with an array of pointers,
which Fortran does not directly support.  We can either introduce a
wrapper type that has an array component (possibly different wrappers
for different types/kinds), _or_ we can use F2003 C_PTR.  The latter
is probably less elegant in the long term but probably represents a
more minimal change:


```fortran
   subroutine put_1_to_xgrid_order_1(d_addrs, x_addrs, xmap, isize, jsize, xsize, lsize)
   use, intrinsic :: iso_c_binding, only: c_ptr, c_f_pointer
   type (c_ptr), dimension(:), intent(in) :: d_addrs
   type (c_ptr), dimension(:), intent(in) :: x_addrs
   type (xmap_type),              intent(inout) :: xmap

   ...

   real, pointer, dimension(:,:) :: d
   real, pointer, dimension(:) :: x

   ...
      call c_f_pointer(x_addrs(1), x, [xsize])
      ...
         call c_f_pointer(d_addrs(l), d, [isize, jsize])

```


So, trying to formulate a recipe:

* The declaration of the "target" of a Cray pointer must be converted from fixed size to a Fortran pointer of deferred shape.   If the Cray pointer is associated with multiple ranks/types/kinds then multiple Fortran pointers must be used.   If the "target" lower bounds are not 1, then further attention is necessary.  (Hopefully rare.)
* The Cray pointer association statement is replaced with a Fortran 2003 `c_ptr` declaration for the "address" component of the pointer.  Often this statement can be eliminated, as the "address" component may come from a passed dummy argument as it was in the case above.
```Fortran
   real, dimension(N) :: x
   pointer(p_x, x)
```
becomes
```Fortran
   real, pointer, dimension(:) :: x
```
* The "address" assignment statement is replaced with a call to `c_f_pointer()` with the shape of the original target declaration.

```Fortran
   p_x = p_other
```
becomes
```Fortran
   call c_f_pointer(p_x, x, [N]) ! 3rd arg is shape from original target
```
* References to LOC() are replaced with references to c_loc.   Note that c_loc has some restrictions on what Fortran entities can be used.   But these restrictions should generally not be an issue with legacy code.  (E.g, polymorphism would throw in a monkey wrench.   But probably would with Cray pointers too.)
* Arguments to LOC() must either have the TARGET attribute or be Fortran pointers themselves.
```Fortran
   real :: y(10)
   ...
   p_x  = LOC(y)
```
becomes
```Fortran
   real, target :: y(10)
   p_x = c_loc(y)
```

* When Cray pointers are passed between procedures, they are stored in 64-bit integers.   These arguments should now be Fortran c_ptr's.
```Fortran
   integer(LONG_KIND), dimension(:), intent(in) :: d_addrs
```
becomes
```Fortran
   type (c_ptr), dimension(:), intent(in) :: d_addrs
```

* A consistent naming style is useful.   Since FMS is using ```x_addrs``` we should just preserve those names.  If they want a name that is less misleading, a global replace on "_addrs" ought to be straightforward.

