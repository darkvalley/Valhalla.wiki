# Valhalla Multi-Angle Camera

**Stable v1.7.7** — image-based camera editor for ComfyUI. Created by Werner de Jong, free to use under MIT.

![Schematic of the camera editor](https://raw.githubusercontent.com/darkvalley/Valhalla/main/ComfyUI/Valhalla_Multi_Angle_Camera/docs/images/camera-editor.svg)

*Illustration of the controls, not a screenshot or generated result.*
I was kinda fed up that I had to remember what prompt to use and which trigger etc. + that I could only generate one image at a time, from a certain camera angle. So I combined the two in a camera angle editor that is able to create the prompts needed, from the supported camera angles and feed all desired angle shots into the comfyUI engine to create the images. 

As I am very bad in imagining text to the effect I added an omni directional viewer for the flat object and in batch mode create the camera angles "in space" around the object so you know what is generated. 

Select a LoRA profile from the drop down list + move a camera around a flat reference image and obtain the matching prompt and suggested sampling steps. 

Select multiple positions for batch list processing. The node never modifies the input image, reconstructs the subject in 3D, loads LoRA weights or performs inference.

Happy camera snapping!

And if you like it... https://ko-fi.com/darkvalley coffee tips are always welcome. :)

p.s. if you want more profiles for another lora or engine, you can simply add them in the node JSON object camera_lora_profiles_v1.3.0.json Before editing, make a copy of the file and give it a higher version number, e.g. camera_lora_profiles_v1.3.1.json No need to delete the old version. The node always selects the newest version.

## Start
- [Installation and quick start](Camera-Installation-and-Quick-Start)
- [Camera controls](Camera-Controls)
- [Batch angles](Camera-Batch-Angles)
- [LoRA profiles and steps](Camera-LoRA-Profiles)
- [Workflow examples](Camera-Workflow-Examples)
- [Troubleshooting](Camera-Troubleshooting)

[Full source guide](https://github.com/darkvalley/Valhalla/tree/main/ComfyUI/Valhalla_Multi_Angle_Camera) · [Download v1.7.7](https://github.com/darkvalley/Valhalla/releases/tag/multi-angle-camera-v1.7.7)
