3D Vector class.  The bulk of this class contains operation overloads to simplify vector math.

###Syntax###
    class Vector2  

###Constructors###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | Vector2() | Default constructor |
| Public | Vector2(f32 x, f32 y, f32 z) | Constructor containing and x, y, and z value for the vector |
| Public | Vector2(f32 s) | Constructor containing an equal x, y, and z value for the vector |
| Public | Vector2(const Vector2& otherV) | Constructor containing an existing vector.  Sets the new vector to the current one |  

###Properties###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | x | x value of the vector |
| Public | y | y value of the vector |
| Public | z | z value of the vector |

###Operation Overloads###
| Operation | Description|
|:----------------------- |:--------------------------------------------------------------|
| operator-() | Negates a Vector |
| operator=(const Vector2& other) | Sets this vector equal to other |
| operator+(const Vector2& other) | Returns a new Vector that is the sum of this vector and the other vector |
| operator+=(const Vector2& other) | Returns a new Vector that is the sum of this vector and the other vector |
| operator+(const f32 val) | Returns a new Vector that is the sum of this vector and our parameter |
| operator+=(const Vector2& other) | Returns a new Vector that is the sum of this vector and our parameter |
| operator-(const Vector2& other) | Returns a new Vector that is the subtraction of this vector and the other vector |
| operator-=(const Vector2& other) | Returns a new Vector that is the subtraction of this vector and the other vector |
| operator-(const f32 val) | Returns a new Vector that is the subtraction of this vector and our parameter |
| operator-=(const f32 val) | Returns a new Vector that is the subtraction of this vector and our parameter |
| operator*(const Vector2& other) | Returns a new Vector that is the product of this vector and the other vector |
| operator*=(const Vector2& other) | Returns a new Vector that is the product of this vector and the other vector  |
| operator*(const f32 val) | Returns a new Vector that is the product of this vector and our parameter |
| operator*=(const f32 value) | Returns a new Vector that is the product of this vector and our parameter |
| operator/(const Vector2& other) | Returns a new Vector that is the quotient of this vector and the other vector |
| operator/=(const Vector2& other) | Returns a new Vector that is the quotient of this vector and the other vector  |
| operator/(const f32 val) | Returns a new Vector that is the quotient of this vector and our parameter |
| operator/=(const f32 value) | Returns a new Vector that is the quotient of this vector and our parameter |
|operator<<(std::ostream& os, const Vector2& vector) | Prints out our vector (used for debugging purposes) | 

###Functions###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | DotProduct(const Vector2 vector) | Returns the Dot Product of this vector and another vector |
| Public | CrossProduct(const Vector3& p) | Returns the Cross product of this vector and another vector |
| Public | Length | :8ball: Returns the Length of this vector | 
| Public | Normalize | Normalizes the vector | 
| Public | GetNormalize | Gets the normalized value of a vector |
| Public | UnitX | Returns a vector only in the X direction | 
| Public | UnitY | Returns a vector only in the Y direction | 
| Public | UnitZ | Returns a vector only in the Z direction | 
| Public | Equals(Vector2 other, f32 tolerance) | Finds if this Vector and another Vector are equal (based upon a given tolerance) |


###Remarks###
Almost everything is tagged as 'inline' to increase the speed of our operations.

See also:  
[Math](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/Math)  
[MathCore](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/MathCore)  
[Types](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/Types)  
[Vector2](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/Vector2)