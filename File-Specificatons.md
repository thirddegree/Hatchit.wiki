## Scene

## Render Pass
```
{
     // List of render texture GUIDs in a SPECIFIC order
     // i.e. color, normal, etc.
     // Basically, it has to match the order of the shaders
    "Input": [
        "PATH",
        "PATH",
        "PATH"    
    ],
    "Output": [
        "PATH",
        "PATH"
    ]
}
```

## Render Target
```
{
    "Width": ...,
    "Height": ...,
    "Format": "BGRA"
}
```

## Pipeline
```
{
	"Shaders": {
		"spv": {
			"Vertex": "raptor_VS.spv",
			"Fragment": "raptor_FS.spv",
			"Geometry": null,
			"Tess_Control": null,
			"Tess_Eval": null,
			"Compute": null
		},
		"cso": {
			"Vertex": null,
			"Fragment": null,
			"Geometry": null,
			"Tess_Control": null,
			"Tess_Eval": null,
			"Compute": null
		}
	},
	"ShaderVariables": [

	],
	"RasterState": {
		"PolygonMode": "Solid",
		"CullMode": "Back",
		"FrontCounterClockwise": true,
		"DepthClampEnable": true,
		"DiscardEnable": false,
		"LineWidth": 1.0
	},
	"MultisampleState": {
		"SampleCount": 1,
		"MinSamples": 1.0,
		"PerSampleShading": false
	}
}
```

## Material
```
{
    // This is the GUID of the parent pipeline
    "Pipeline": "PATH",

    // This is the GUID of the parent pipeline's render pass
    "RenderPass": "PATH",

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