## name.rea

### mesh description

The mesh data starts with a line that looks like:
```
 **MESH DATA** 6 lines are X,Y,Z;X,Y,Z. Columns corners 1-4;5-8 
```

It is followed by a header that specifies the number of elements and number of dimensions :

```
        16384  3       16384           NEL,NDIM,NELV 
```

Next, there is a list of the elements, giving each an index (IDX) and eight corners (corner{1,2,3,4,5,6,7,8}{x,y,z}):

```
            ELEMENT         IDX [    1a]  GROUP  0
  corner1x      corner2x      corner3x      corner4x
  corner1y      corner2y      corner3y      corner4y
  corner1z      corner2z      corner3z      corner4z
  corner5x      corner6x      corner7x      corner8x
  corner5y      corner6y      corner7y      corner8y
  corner5z      corner6z      corner7z      corner8z
```
the contents of the bracket and the group are unused.

Finally, there is a listing of element faces, the form of which depends on the number of elements
### NELM < 1000
```
 T  E1 F1 E2 F2  0.00000       0.00000       0.00000
```
`T` is the type of face (e.g. `E` for internal, `P` for periodic, `I` for insulating).
`E1` and `E2` are the element indices of the two elements that share the face.
`F1` and `F2` are the face-normal indices for the first and second element (e.g. `f = 1` for +x, `f = 2` for -x, etc.).
### 1,000 <= NELM <= 1,000,000
```
 T  E1   E2       F       0.00000       0.00000       0.00000
```
`E1` is split into the last digit and the preceeding digits, `E1 = {e,f}`, `e` is then the index of the first element sharing the face (`E1` from before) and `f` is the corresponding face index.
`E2` is the index of the second element sharing the face and is only read for periodic boundaries.
`F` is the face of E2 that borders E1.

### NELM > 1,000,000
```
 T E1 F1 F2 0.00000 0.00000 0.00000
```
with the same definitions as NELM < 1,000.

### Symmetry
Both sides of the face must be specified.
For example, if there is a line:
```
 P  11   2       0       0.00000       0.00000       0.00000
```
there must also be the line:
```
 P  22   1       0       0.00000       0.00000       0.00000
```

## name.map
