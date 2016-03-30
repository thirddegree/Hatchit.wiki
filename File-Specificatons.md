## Scene

## Render Pass
```
{
    "GUID": "{00000000-0000-0000-0000-000000000000}",

     // List of render texture GUIDs in a SPECIFIC order
     // i.e. color, normal, etc.
     // Basically, it has to match the order of the shaders
    "Input": [
        "{00000000-0000-0000-0000-000000000000}",
        "{00000000-0000-0000-0000-000000000000}",
        "{00000000-0000-0000-0000-000000000000}"    
    ],
    "Output": [
        "{00000000-0000-0000-0000-000000000000}",
        "{00000000-0000-0000-0000-000000000000}"
    ]
}
```

## Render Target
```
{
    "GUID": "{00000000-0000-0000-0000-000000000000}",
    "Width": ...,
    "Height": ...,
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
    "ShaderVariables": [
        {
            "Name": "...",
            "Type": "...",
            "Value": "..."
        }
    ],
    "RasterState": {
        "PolygonMode": "...",             // "Solid", "Line"
        "CullMode": "...",                // "None", "Front", "Back"
        "FrontCounterClockwise": ...,     // True/False
        "DepthClampEnable": ...           // True/False
        "DiscardEnable": ...              // True/False
        "LineWidth": ...                  // Float
    },
    "MultisampleState": {
        "SampleCount": ...,               // 1, 2, 4, 8, 16, 32, 64
        "MinSamples": ...,                // Float
        "PerSampleShading": ...           // True/False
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