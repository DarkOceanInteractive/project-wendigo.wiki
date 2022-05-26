This project uses PSX shaders based on [this work](https://github.com/Kodrin/URP-PSX). They give a PlayStation 1 era aspect to objects that use it applied on.

# Migrating to PSX shader

If you have an object using a default Unity shader or any other shader, unless you need very specific features that the PSX shader doesn't include, you might want to apply the PSX shader to your object. Otherwise, it won't have the desired PS1 look and might stand out if all other object around it use the PSX shader.

- **Step 1**: Click on the object you want to apply the shader on
- **Step 2**: In the Inspector, find its `Base Map` field.

    <div align="center">
        <img src="https://user-images.githubusercontent.com/42178413/170583912-1d002d48-dbd0-4bc1-aac7-768c47a85523.png" alt="Material view in the Inspector"/>
        <p>Material view in the Inspector</p>
    </div>

- **Step 3**: Copy the material properties you want to keep. You can find yourself in 2 cases from here:
    - If your object only has a base color, then click on it an copy it

        <div align="center">
            <img src="https://user-images.githubusercontent.com/42178413/170584208-909102c7-31ed-4111-b448-dddfda4c3d43.png" alt="Copy the color hexadecimal code"/>
            <p>Copy the color hexadecimal code</p>
        </div>

    - If your object has a texture, click on it to open it in the project files explorer

        <div align="center">
            <img src="https://user-images.githubusercontent.com/42178413/170584674-9fdef46c-e649-42a0-8b2c-8e5c8490aaa5.png" alt="Click on the texture preview icon in the Inspector"/>
            <p>Click on the texture preview icon in the Inspector</p>
        </div>
        <div align="center">
            <img src="https://user-images.githubusercontent.com/42178413/170584590-8578d6c9-cfc3-486f-ae30-fa08f753cdfe.png" alt="The texture should open in the project files explorer"/>
            <p>The texture should open in the project files explorer</p>
        </div>

- **Step 4**: Change the shader to `Shader Graphs > URP_PSX_PBR_Master` if you want light to apply to your object, `Shader Graphs > URP_PSX_Unlit_Master` otherwise.

    <div align="center">
        <img src="https://user-images.githubusercontent.com/42178413/170585325-3901f8fa-bc08-4d2a-82c6-6be4d610b72c.png" alt="Change the shader"/>
        <p>Change the shader</p>
    </div>

    - If your original shader had a base color, paste its hexadecimal code you copied earlier in the new shader's `BaseColor` field
    - If your original shader had a texture, drag it from the project files explorer to the new shader's `MainTex` field

    <div align="center">
        <img src="https://user-images.githubusercontent.com/42178413/170585846-7015a7e8-26f4-459a-b3ab-3cc3c6008c6e.png" alt="Set the desired fields accordingly"/>
        <p>Set the desired fields accordingly</p>
    </div>

- **Step 5**: Check all the shader's check boxes except `UsePixelation`. Uncheck `IsSpecular` if you don't want your surface to look too metallic (by reflecting too much light).

## Result

If the shader is correctly applied, it should look more pixelized and shaky like in the following animation:

<div align="center">
    <img src="https://user-images.githubusercontent.com/42178413/170587104-b0663083-347c-4fb2-94d2-3594cbbddb3e.gif" alt="Shader demo"/>
</div>
