A transform object contains matrices representing a transformation. These matrices cover rotation, translation, scale, and the total or net transformation. The object can then be used to apply transformations to other transformation matrices.
 
###Inheritance Hierarchy###
None

###Syntax###
    class Transform

###Constructors###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | Transform | Default constructor |
| Private | ~Transform | Default destructor |

###Properties###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Private | rotateMatrixX | Pointer to D3DXMATRIX representing an x rotation transformation. |
| Private | rotateMatrixY | Pointer to D3DXMATRIX representing an y rotation transformation. |
| Private | rotateMatrixZ | Pointer to D3DXMATRIX representing an z rotation transformation. |
| Private | scaleMatrix | Pointer to D3DXMATRIX representing a scale transformation. |
| Private | transformMatrix | Pointer to D3DXMATRIX representing the total transformation. |
| Private | translateMatrix | Pointer to D3DXMATRIX representing a translation transformation. |

###Methods###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | applyTransformation(D3DXMATRIX* otherTransform) | Applies a transformation on the objects transformation matrix by doing the matrix multiplication, transformMatrix by otherTransform). |
| Public | createIdentity() | Returns a pointer to a D3DXMATRIX that is an identity matrix. |
| Public | createTransform() | Creates the transformation matrix by multiplying the rotation matrices, scale matrix, and translation matrix and storing it in transformMatrix. |
| Public | getTransformMatrix() | Returns a pointer to a D3DXMATRIX that the transform's transformMatrix. |
| Public | resetRotationMatrix() | Sets all three rotation matrices and the transform matrix to the identity matrix. |
| Public | resetScaleMatrix() | Sets the scale matrix and the transform matrix to the identity matrix. |
| Public | resetTransformMatrix() | Sets the transform matrix to the identity matrix. |
| Public | resetTranslateMatrix() | Sets the translation matrix and the transform matrix to the identity matrix. |
| Public | rotateX(float angle) | Takes an angle in degrees and applies the rotation to the x rotation matrix. |
| Public | rotateY(float angle) | Takes an angle in degrees and applies the rotation to the y rotation matrix. |
| Public | rotateZ(float angle) | Takes an angle in degrees and applies the rotation to the z rotation matrix. |
| Public | scale(float x, float y, float z) | Applies an x, y, and z scale to the scale matrix. |
| Public | translate(float x, float y, float z) | Applies an x, y, and z translation to the translation matrix. |

###Remarks###
None

See also:  
None