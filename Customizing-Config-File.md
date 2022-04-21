The awesomeshot config file contains a variable that gives you total freedom over customizing how an image is edited.

## Table of Contents

- [Config File Location](#config-file-location)
- [Screenshot Result PATH](#screenshot-result-path)
- [Convert File Screenshot to PNG](#convert-file-screenshot-to-png)
- [Backup Screenshot File](#backup-screenshot-file)
  - [Backup PATH](#backup-path)
- [Convert](#convert)
  - [Title Bar](#title-bar)
    - [Add on Image](#add-on-img)
    - [Width & Height Bar](#width-and-height-bar)
      - [Width Bar](#width-bar)
      - [Height Bar](#height-bar)
    - [Title Bar Color](#title-bar-color)
  - [First Border](#first-border)
    - [First Border Color](#first-border-color)
    - [First Border Size](#first-border-size)
  - [Rounded Corner](#rounded-corner)
  - [Second Border](#second-border)
    - [Second Border Color](#second-border-color)
    - [Second Border Size](#second-border-size)
  - [Shadow](#shadow)
    - [Shadow Color](#shadow-color)
    - [Shadow Size](#shadow-size)
  - [Footer](#footer)
    - [Footer Text](#footer-text)
    - [Footer Position](#footer-position)
    - [Footer XY](#footer-xy)
    - [Footer Font](#footer-font)
    - [Footer Font Size](#footer-font-size)
    - [Footer Foreground](#footer-foreground)
    - [Footer Background](#footer-background)
- [Open Image After Image Edited](#open-image-after-image-edited)

## <a name="config-file-location"></a>Config File Location
The awesomeshot config file is `$HOME/.config/awesomeshot/awesomeshot.conf` and awesomeshot will generate the default config on the first run.
> **NOTE**: Awesomeshot will not replace the config file if already exists, if you want back to default config you can regenerate with argument `-c` or `--config`, it will ask `Do you want to generate default config [y/N]` if config already exists.

```bash
awesomeshot -c
```

## <a name="screenshot-result-path"></a>Screenshot Result PATH
> **NOTE**: This variable works for argument `-a` or `--auto`. Make sure when your phone takes a screenshot the result file image PATH is the same as this variable. Default my phone screenshot result image PATH on `/sdcard/Pictures/Screenshots`. If not the same, edit this variable value

You can check your default screenshot PATH by:

1. Take a Screenshot
2. Go to Gallery
3. Select album `Screenshot`
4. Select the last image
5. Click menu detail info

![doc_2022-04-02_22-45-37](https://user-images.githubusercontent.com/66439853/161390750-0350ce2d-65f1-4465-92e1-7f5ef6a66b10.png)

## <a name="convert-file-screenshot-to-png"></a>Convert File Screenshot to PNG
This variable serves to set the converted image with file type non PNG, change this value to blank or whatever for disable function and "yes" for enable function.

> **NOTE**: `ImageMagick` requires a `PNG` file type to be able to convert, make sure if your default screenshot is not PNG you have to enable this variable

```bash
convert_to_png="yes"
```

## <a name="backup-screenshot-file"></a>Backup Screenshot File
This variable serves to function to backup original photo (screenshot result), change this value to blank or whatever for disable function and "yes" for enable function

```bash
backup="yes"
```

### <a name="backup-path"></a>Backup PATH
This variable serves to set the original photo backup PATH

```bash
path_backup="/sdcard/DCIM/awesomeshot"
```

## <a name="convert"></a>Convert
This variable is option for imagemagick execute

## <a name="title-bar"></a>Title Bar
This variable serves to convert the title bar when editing the image, change this value to blank or whatever for disable convert and "yes" for enable function

```bash
convert_titlebar="yes"
```

### <a name="add-on-img"></a>Add on Image
This variable serves to set where the title bar is placed, if "yes" the title bar add to the image, if blank or whatever the title bar will be added out of the image

```bash
add_on_img=""
```

### <a name="width-and-height-bar"></a>Width & Height Bar
This variable serves to set the width and height size of title bar.

> **NOTE (Bug Found)**: Sometimes the title bar result is too big or too small, you can calculate the width & height title bar by getting info width & height of the image with `ImageMagick` and then swap the two positions into variable
>> ```bash
>>  width_img=$(magick ${file_name} - format "%w" info:)
>>  height_img=$(magick ${file_name} - format "%h" info:)
>>
>>  if (( ${width_img} > ${height_img} )); then
>>    height_img=${width_img}
>>  elif (( ${width_img} < ${height_img} )); then
>>    width_img=${height_img}
>>  fi
>> ```

#### <a name="width-bar"></a>Width Bar

```bash
width_img=500
```

#### <a name="height-bar"></a>Height Bar

```bash
height_img=1000
```

### <a name="title-bar-color"></a>Title Bar Color
This variable serves to set titlebar color, if you want to custom the color, you can change this value with hex color or use the one in the array list.

```bash
border_color="${hex_color[0]}"
```

> For example I change the Hex Color to Dark Gray by changing the index array list to `${hex_color[2]}` or `#282C34`

|Title Bar Light|Title Bar Dark|
|--|--|
|![titlebar_white](https://user-images.githubusercontent.com/66439853/163757515-f876be81-69c2-4ff5-8362-59f668147a23.png)|![titlebar_dark](https://user-images.githubusercontent.com/66439853/163757559-456973dc-4a62-4bb9-ad33-be5164d9e7c7.png)|

- First Image:

```bash
titlebar_color="${hex_color[0]}"
```

- Second Image:

```bash
titlebar_color="${hex_color[2]}"
```

## <a name="first-border"></a>First Border
This variable serves to convert tiny first border (background image) when editing the image, change this value to blank or whatever for disable convert and 'yes' for enable function

```bash
convert_first_border="yes"
```

### <a name="first-border-color"></a>First Border Color
This variable serves to set tiny first border color (background image), change this value to 'none' for transparent background, if you want to custom the color, you can change this value with hex color or use the one in the array list.

```bash
first_border_color="${hex_color[0]}"
```

> For example I change the Hex Color to Blue Sky by changing the index array list to `${hex_color[3]}` or `#A8D7FE`

|White|Blue Sky|
|--|--|
|![neofetch](https://user-images.githubusercontent.com/66439853/161391532-c8416092-4562-4aa7-8655-f286b75a7e47.png)|![neofetch2](https://user-images.githubusercontent.com/66439853/161391629-d51ac689-d754-4279-9be7-192428ee680d.png)|

### <a name="first-border-size"></a>First Border Size
This variable serves to set how many size of the first border
> NOTE: make sure this value is small, otherwise it will look weird

```bash
first_border_size=50
```

> For example I change the value to lower, it will give minimize background-size

|50|15|
|--|--|
|![neofetch2](https://user-images.githubusercontent.com/66439853/161391629-d51ac689-d754-4279-9be7-192428ee680d.png)|![neofetch2-15](https://user-images.githubusercontent.com/66439853/161391968-1fbf7e90-825d-406d-80e6-643a5a88b686.png)|

## <a name="rounded-corner"></a>Rounded Corner
This variable serves to convert a rounded corner, change this value to blank or whatever for disable convert, and "yes" for enable function

```bash
convert_rounded="yes"
```

This variable serves to set how many rounded corners

```bash
border_radius=10
```

![2022-04-02_23-02](https://user-images.githubusercontent.com/66439853/161391366-b83660a1-333e-44f8-8589-413b304ea3b3.png)

## <a name="second-border"></a>Second Border
This variable serves to convert border (background image) when editing the image, change this value to blank or whatever for disable convert and 'yes' for enable function

```bash
convert_second_border="yes"
```

### <a name="second-border-color"></a>Second Border Color
This variable serves to set border color (background image), change this valueto 'none' for transparent background, if you want to custom the color, you can change this value with hex color or use the one in the array list.

```bash
second_border_color="${hex_color[0]}"
```

> For example I change the Hex Color to Blue Sky by changing the index array list to `${hex_color[3]}` or `#A8D7FE`

|White|Blue Sky|
|--|--|
|![neofetch](https://user-images.githubusercontent.com/66439853/161391532-c8416092-4562-4aa7-8655-f286b75a7e47.png)|![neofetch2](https://user-images.githubusercontent.com/66439853/161391629-d51ac689-d754-4279-9be7-192428ee680d.png)|

### <a name="second-border-size"></a>Second Border Size
This variable serves to set how many size of the second border

```bash
second_border_size=50
```

> For example I change the value to lower, it will give minimize background-size

|50|15|
|--|--|
|![neofetch2](https://user-images.githubusercontent.com/66439853/161391629-d51ac689-d754-4279-9be7-192428ee680d.png)|![neofetch2-15](https://user-images.githubusercontent.com/66439853/161391968-1fbf7e90-825d-406d-80e6-643a5a88b686.png)|

## <a name="shadow"></a>Shadow
This variable serves to convert the shadow of the image, change this value to blank or whatever for disable function, and "yes" for enable function.

```bash
convert_shadow="yes"
```

### <a name="shadow-color"></a>Shadow Color
This variable serves to set shadow color, if you want to custom the color, you can change this value with hex color or use the one in the array list.

```bash
shadow_color="${hex_color[1]}"
```

> For example I switch color between border-color and shadow-color

|Border-Color White with Shadow-Color Black |Border-Color Black with Shadow-Color White |
|--|--|
|![neofetch](https://user-images.githubusercontent.com/66439853/161391532-c8416092-4562-4aa7-8655-f286b75a7e47.png)|![neofetch-black](https://user-images.githubusercontent.com/66439853/161392284-5b5f1f57-24e8-44de-8ae0-d40404a88dee.png)|

- First Image:

```bash
border_color="${hex_color[0]}"
shadow_color="${hex_color[1]}"
```

- Second Image:

```bash
border_color="${hex_color[1]}"
shadow_color="${hex_color[0]}"
```

### <a name="shadow-size"></a>Shadow Size
This variable serves to set shadow size, this variable has four values:

```bash
shadow_size="75x30+0+30"
```

that mean:
- the bottom shadow is x75
- the right shadow is +30
- the top shadow is +0
- the left shadow is +30

![shadow-size](https://user-images.githubusercontent.com/66439853/161392872-c45d5cbd-3187-4ac3-b517-65add3fa9884.png)

## <a name="footer"></a>Footer
This variable serves to convert the footer text, change this value to blank or whatever for disable function, and "yes" for enable function.

```bash
convert_footer="yes"
```

### <a name="footer-text"></a>Footer Text
This variable serves to set the text of the footer, if you want to use an icon you can search on [Nerd Font Cheat Sheet](https://www.nerdfonts.com/cheat-sheet).
> **NOTE**: if you use icons from Nerd Fonts, make sure "footer_font" uses nerd fonts too!

```bash
footer_text=" Shot by Awesomeshot"
```

|Default Footer|Custom Footer|
|--|--|
|![neofetch-footer](https://user-images.githubusercontent.com/66439853/161393612-8171ade3-a868-438d-8095-6822a10e5434.png)|![neofetch-custom-footer](https://user-images.githubusercontent.com/66439853/161393630-3655f3bf-cc55-474b-bc0d-70ee36e71e42.png)|


### <a name="footer-position"></a>Footer Position
This variable serves to set the text position of the footer, the value contains 8 wind directions:
- `NorthWest`
- `North`
- `NortEast`
- `West`
- `Center`
- `East`
- `SouthWest`
- `South`
- `SouthEast`

```bash
footer_position="South"
```

### <a name="footer-xy"></a>Footer XY
This variable serves to set the position of "X" and "Y"
> **NOTE**: The first value to define `X` and the second value to define `Y`

```bash
footer_xy="+0+45"
```

### <a name="footer-font"></a>Footer Font
This variable serves to set the font used when converting, you can check the list of fonts available to use for ImageMagick by command: 

```bash
magick convert -list font | grep -iE 'font:.*'
```

![love-linux](https://user-images.githubusercontent.com/66439853/161394094-b02e1d04-cac3-4d6f-ad73-3b9300b72536.png)

> **NOTE**: Default value `JetBrains-Mono-Medium-Nerd-Font-Complete`

```bash
footer_font="JetBrains-Mono-Medium-Nerd-Font-Complete"
```

### <a name="footer-font-size"></a>Footer Font Size
This variable serves to set font size

```bash
footer_font_size=25
```

|25|15|
|--|--|
|![love-linux](https://user-images.githubusercontent.com/66439853/161394094-b02e1d04-cac3-4d6f-ad73-3b9300b72536.png)|![love-linux-15](https://user-images.githubusercontent.com/66439853/161394306-8f582643-f00e-451e-9e20-83736d9edf00.png)|

### <a name="footer-foreground"></a>Footer Foreground
This variable serves to set the text color, if you want to custom the color, you can change this value with a hex color or use the one in the array list.

```bash
footer_foreground="${hex_color[1]}"
```

### <a name="footer-background"></a>Footer Background
This variable serves to set footer background color (background text), change this value to "none" for a transparent background, if you want to custom the color, you can change this value with hex color or use the one in the array list.

```bash
footer_background="none"
```

## <a name="open-image-after-image-edited"></a>Open Image After Image Edited
This variable serves to open the result of the image (when editing is finished), change this value to blank or whatever for disable function, and "yes" for enable function.

```bash
open_image=""
```