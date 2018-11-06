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
