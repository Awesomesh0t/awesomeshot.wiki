The awesomeshot config file contains a variable which gives you total freedom over customizing how image is edited.

## Table of Contents

- [Config File Location](#config-file-location)
- [Screenshot Result PATH](#screenshot-result-path)
- [Backup Screenshot File](#backup-screenshot-file)
  - [Backup PATH](#backup-path)
- [Convert](#convert)
  - [Rounded Corner](#rounded-corner)
  - [Border](#border)
    - [Border Color](#border-color)
    - [Border Size](#border-size)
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
- [Convert File Screenshot to PNG](#convert-file-screenshot-to-png)
- [Open Image After Editing Image](#open-image-after-editing-image)

## <a name="config-file-location"></a>Config File Location
The awesomeshot config file is `$HOME/.config/awesomeshot/awesomeshot.conf` and awesomeshot will generate default config on first run.
> **NOTE**: Awesomeshot will not replace the config file if already exists, if you want back to default config you can regenerate with argument `-c` or `--config`, it will ask `Do you want to generate default config [y/N]` if config already exists.

```bash
awesomeshot -c
```

## <a name="screenshot-result-path"></a>Screenshot Result PATH
> **NOTE**: Make sure when your phone take screenshot the result file image PATH is same with this variable. Default my phone screenshot result image PATH on `/sdcard/Pictures/Screenshots`. If not same, edit this variable value

![result_image_path2](https://user-images.githubusercontent.com/66439853/155513638-53a6f7e7-b333-46ba-811f-926573f869b6.png)

## <a name="backup-screenshot-file"></a>Backup Screenshot File
This variable is option for backup screenshot image file, you can `enable` or `disable` backup image with edit the value of variable (default value is `yes`)

![backup](https://user-images.githubusercontent.com/66439853/155525311-65ef6cc4-85b6-4d5e-b93e-4ef4d5815113.png)

### <a name="backup-path"></a>Backup PATH
This variable is location backup file original photo or screenshot (default value is `${HOME}/.config/awesomeshot/backup`

![path_backup](https://user-images.githubusercontent.com/66439853/155525786-187204c9-bd6e-47f8-a9ae-57ec3a18b4c5.png)

## <a name="convert"></a>Convert
This variable is option for imagemagick execute

## <a name="rounded-corner"></a>Rounded Corner
This variable handle border-radius of image. you can edit rounded size by editing this variable

![Screenshot_2022-02-24_20-42-44](https://user-images.githubusercontent.com/66439853/155535728-250ad7ed-9f54-4f4c-a6e5-9afc211d4a2b.png)

> Default rounded size is `15`

![border_radius](https://user-images.githubusercontent.com/66439853/155536594-7cf548cb-35c4-4a05-ab8c-5009a4701a3b.png)

## <a name="border"></a>Border
This variable handle background image color

### <a name="border-color"></a>Border Color
> **NOTE**: This variable value using Hex Color (Default value `#F8F9FA` white color)

![border_color](https://user-images.githubusercontent.com/66439853/155537964-35b913b8-ca66-4286-8186-aebc35cf98ab.png)

> For example I change the Hex Color to Blue Sky `#A8D7FE`

![image](https://user-images.githubusercontent.com/66439853/155538500-f226d4a0-34a3-49c1-b9f0-b5750af39916.png)

### <a name="border-size"></a>Border Size
> This variable handle of border background size (Default border-size `70`)

![border_size](https://user-images.githubusercontent.com/66439853/155538890-2cbb6f17-aa2e-41c3-828d-fc4fb7e20b75.png)

> For example I change the value to lower, it will give minimize background size

![image](https://user-images.githubusercontent.com/66439853/155539593-8f6e4fb1-c429-4af5-8b68-39d377fcc054.png)

## <a name="shadow"></a>Shadow
This variable handle shadow color between image and border (background) color

### <a name="shadow-color"></a>Shadow Color
> **NOTE**: This value variable same with `border-color`. Yup! using Hex Color (Default value `#000000` black color)

![shadow](https://user-images.githubusercontent.com/66439853/155540774-29fa54c2-7e4a-48f9-bdbd-ccfe8a510be6.png)

> For example I change the Hex Color to Blue

![image](https://user-images.githubusercontent.com/66439853/155542111-feb3ea86-9657-405d-b547-b4b6133ff886.png)

### <a name="shadow-size"></a>Shadow Size
This variable handle shadow stroke

## <a name="footer"></a>Footer
This variable handle watermark image

### <a name="footer-text"></a>
This value display text or watermark on the image
> Default value : ` Shot by Awesomeshot`

![image](https://user-images.githubusercontent.com/66439853/155548160-71a7f3cd-31fc-4291-b66c-af6c179f734a.png)
