# Instance Renderer

A lightweight, code-driven GPU instance renderer built on Unity's Batch Renderer Group (BRG).

Green Instance Renderer makes high-performance mesh instancing accessible in just three function calls — no inspector setup, no complex configuration. Register your meshes, upload your transforms, and let the GPU handle the rest.

---

## How It Works

- Call Generate to make an uploader, this will return the uploader ID
> PropUploaderID myUploader = AssetGreenRenderer.Instance.Generate( );

- Call Register with the uploader ID, the max amount of objects to render, the mesh you wish the uploader to use and if it should be Lit or Unlit, it needs 3 mesh for LODs
> AssetGreenRenderer.Instance.Register ( myUploader, lod0Mesh, isLOD0Lit, lod1Mesh, isLOD1Lit lod2Mesh, isLOD2Lit, limit );

- Call Upload with the ID and the positions you wish to render
> AssetGreenRenderer.Instance.Upload ( myUploader, positionsList, rotationsList, scalesList );

- Call Unregister to free allocated memory and delete the uploader if there's no need to use it
> AssetGreenRenderer.Instance.Unregister ( myUploader );

That's it. Instances are rendered immediately, with LOD, shadows, and culling handled automatically.

---
