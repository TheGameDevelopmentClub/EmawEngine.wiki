2D Vector class.  The bulk of this class contains operation overloads to simply vector math.

###Syntax###
    class Vector2  

###Constructors###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | Vector2() | Default constructor |
| Public | Vector2(f32 x, f32 y) | Constructor containing and x and y value for the vector |
| Public | Vector2(f32 s) | Constructor containing an equal x and y value for the vector |
| Public | Vector2(const Vector2& otherV) | Constructor containing an existing vector.  Sets the new vector to the current one |  

###Properties###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | x | x value of the vector |
| Public | y | y value of the vector |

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
