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
    "Width": ...,    //Unsigned int (uint32_t); Use 0 to specify that it should match the screen's width
    "Height": ...,   //Unsigned int (uint32_t); Use 0 to specify that it should match the screen's height
    "Format": "BGRA" //"BGRA" and "RGBA" available for now
}
```

## Pipeline
```
{
    "RenderPass" : "PATH",        //Path to a compatible render pass for this pipeline
    "Shaders": {
        "spv": {
            "Vertex":"raptor_VS.spv",
            "Fragment":"raptor_FS.spv",
            "Geometry":"",
            "Tess_Control":"",
            "Tess_Eval":"",
            "Compute":""
        },
        "cso": {
            "Vertex":"",
            "Fragment": "",
            "Geometry":"",
            "Tess_Control":"",
            "Tess_Eval":"",
            "Compute":""
        }
    },
    "ShaderVariables": [
        
    ],
    "InputLayout": [
        {
            "SemanticName": "POSITION",
            "SemanticIndex": 0,
            "Format": "R32G32B32_FLOAT",
            "Slot": 0,
        }
        {
            "SemanticName": "NORMAL",
            "SemanticIndex": 0,
            "Format": "R32G32B32_FLOAT",
            "Slot": 0,
        }
        {
            "SemanticName": "COLOR",
            "SemanticIndex": 0,
            "Format": "R32G32B32A32_FLOAT",
            "Slot": 0,
        }
    ]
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
    ],
    
    "Textures" : [
        "PATH",
        "PATH"
    ]
}
```

## Sampler
```
{
    "FilterMode" : {
        "Mag": "NEAREST",
        "Min": "NEAREST"
    }, //Options are NEAREST and BILINEAR
    "WrapMode" : {
        "U": "WRAP",
        "V": "WRAP",
        "W": "WRAP"
    },//Options are WRAP, CLAMP, BORDER, MIRROR, and MIRROR_ONCE
    "MipMode": "LINEAR",  
    "MipLODBias": 0.0, 
    "MinLOD": 0.0,
    "MaxLOD": 0.0,
    "MaxAnistropy": 8,
    "CompareOp": "COMPARE_OP_NEVER",     //Options are COMPARE_OP_NEVER, COMPARE_OP_LESS, COMPARE_OP_EQUAL, COMPARE_OP_LESS_EQUAL, COMPARE_OP_GREATER, COMPARE_OP_NOT_EQUAL, COMPARE_OP_GREATER_EQUAL, COMPARE_OP_ALWAYS
    "BorderColor": "COLOR_OPAQUE_WHITE", //Options are COLOR_OPAQUE_WHITE, COLOR_OPAQUE_BLACK, COLOR_TRANSPARENT_BLACK
    "ColorSpace" : "LINEAR",             //Options are LINEAR and GAMMA
     
    "Immutable": { //Optional
        "Register": 0,
        "Space": 0,
        "Visibility": "VERTEX"    //Options are ALL, VERTEX, FRAGMENT, GEOMETRY, TESS_CONTROL, TESS_EVAL
    }
}
```