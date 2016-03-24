## Scene

## Render Pass
```
{
    "GUID": "{00000000-0000-0000-0000-000000000000}",
    "Input": {
         // List of render texture GUIDs in a SPECIFIC order
         // i.e. color, normal, etc.
         // Basically, it has to match the order of the shaders
        "RenderTextures": [
            "{00000000-0000-0000-0000-000000000000}",
            "{00000000-0000-0000-0000-000000000000}",
            "{00000000-0000-0000-0000-000000000000}"    
        ]
    },
    "Output": {
        "RenderTextures": [
             "{00000000-0000-0000-0000-000000000000}",
             "{00000000-0000-0000-0000-000000000000}"
        ]
    }
}
```

## Render Texture
```
{
    "GUID": "{00000000-0000-0000-0000-000000000000}",
    "Size": [width, height],
    "Format": "BGRA"
}
```

## Pipeline
```
{
    "GUID": "{00000000-0000-0000-0000-000000000000}",
    "Shaders": {
        "Vertex": "PATH",
        "Pixel": "PATH"
    },
    "ShaderVariables": {

    },
    "RasterState": {

    },
    "MultisampleState": {

    }    
}
```

## Material
```
{
    "GUID": "{00000000-0000-0000-0000-000000000000}",

    // This is the GUID of the parent pipeline
    "Pipeline": "{00000000-0000-0000-0000-000000000000}",

    // This is the GUID of the parent pipeline's render pass
    "RenderPass": "{00000000-0000-0000-0000-000000000000}",

    // This should be an array because that way binding order is preserved
    "ShaderVariables": [
        {
            "Name": "...",
            "Type": "...",
            "Value": "..."
        }
    ]
}
```