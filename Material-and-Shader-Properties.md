
`Material Float` and `Material Color` steps animate a value on an element's shader: a fullscreen transition's `_Progress`, a glow's strength, a dissolve amount, a tint.

* [PUT GIF OF ``01 A fullscreen transition`` (scene ``14 Material and Shader Properties``) HERE]

## Setting one up

1. On the Image, RawImage or TextMeshPro text, **Add Component → UI Material Instance**.
2. Add a `Material Float` or `Material Color` step, and point it at that object (leave the slot empty if it's the player's own).
3. Type the property's name into **Shader Property**, exactly as the shader names it (e.g. `_Progress`, with the underscore).

**UI Material Instance** gives the element its own copy of the material when the game starts. That way the animation can never change the material asset in your project, or every other element that shares it.

If the name is blank or doesn't exist on that shader, the step shows a ⚠ naming the shader and property, and is skipped in the game.

See [Examples: Fullscreen shader transition](Examples#fullscreen-shader-transition) for a complete recipe.

> [!CAUTION]
> **While a [preview](Previewing) or a [recording](Recording-Values) runs, the element shows its own copy of the material.** To change a value by hand then, change it on the copy: it's the material at the bottom of the element's Inspector, named `(Instance)`, and a recording's crosshair button selects it for you. Changing the material asset in your project shows nothing until the preview ends, and does change the asset.

* [PUT GIF OF ``02 Glow and tint`` (scene ``14 Material and Shader Properties``) HERE]

## Two things that break it

> [!WARNING]
> **A stencil `Mask` above the element stops the animation from showing.** Use a **RectMask2D** instead, or untick **Maskable** on the Image. The component warns you if it spots this. Fullscreen overlays usually aren't inside a mask, so the common case is fine.

> [!NOTE]
> **TextMeshPro works, but animates TMP's own material instance.** TMP ignores the usual material slot, so the component uses the text's `fontMaterial` instead.

* [PUT GIF OF ``03 Under a stencil Mask`` (scene ``14 Material and Shader Properties``) HERE]
* [PUT SCREENSHOT OF ``03 Under a stencil Mask`` (scene ``14 Material and Shader Properties``) HERE]

<details>
<summary><b>Under the hood</b></summary>

- The shader property is looked up once with `Shader.PropertyToID`.
- Material steps can only target a UI Material Instance, so there's no Inspector slot that could point an animation at a shared material asset by accident.
- **The Mask problem:** UGUI takes a one-time cached copy of the material for stencil masking (`StencilMaterial.Add`) and never re-syncs it, so animated values never reach the screen. `MaterialPropertyBlock` doesn't work with UGUI at all, so there's no way around it inside a stencil mask.
- **TextMeshPro** ignores `Graphic.material` entirely. The component uses `TMP_Text.fontMaterial`, and never destroys it, since TMP owns it.
- In edit mode the copy is made only by a preview, which gives the element its own material back when it ends, and swaps it back in for a moment if the scene is saved mid-preview. The Inspector's material at the bottom is rebuilt both times, so it never edits the one that's no longer on screen.
- If you write editor code around this, don't read `UIMaterialInstance.Material` from it: the first read creates the instance and assigns it to the Graphic, which changes the scene. Read the Graphic's own material instead.

</details>
