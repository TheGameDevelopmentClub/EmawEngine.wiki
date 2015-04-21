Vertex contains structs for both vertexes and colored vertexes

###Syntax###
    struct Vertex
    struct VertexColor

###Enumeration###
| Enum | Value | 
|:-----------------|:----------|
| VertexStandard | 0 | 
| VertexColored | 1 |
| VertexCount | 2 | 

###Properties###
| Struct | Access | Name | Description |
|:------------- |:--------------|:-------|:-----------|
| Vertex | Public | Position | Vertex Position | 
| Vertex | Public | Normal | The normal of the vertex | 
| Vertex | Public | Texture | The texture coordinates of the vertex | 
| VertexColor | Public | vertexColor | The color of the vertex | 

###Functions###
| Access | Name | Description |
|:------------- |:--------------|:-------|
| Public | GetSize(VertexType type) | Returns the size of the Vertex | 
| Public | GetLayout(VertexType type) | Gets the layout of the vertex | 


###Remarks###

See also:  
[Color](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/Color)  
[Graphics](https://github.com/TheGameDevelopmentClub/EmawEngine/wiki/Graphics)