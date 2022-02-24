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