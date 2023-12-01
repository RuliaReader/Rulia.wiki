## Background

### EN

Rulia has dropped the support of the solid archives since 0.13.0.

The solid archives are extremely slow and barely used for manga packing.

If someone opens a solid archive file after 0.13.0, a dialog will pop up and remind him what's going on.

### Zh-Hans

Rulia 在 0.13.0 后不再支持固实压缩包.

固实压缩包不支持随机访问，因此速度非常慢，而且在漫画文件中出现频率较少.

如果您在 0.13.0 中打开一个固实压缩包，Rulia 会弹窗进行提示，感谢您的理解.

## What are Solid archives

### En

Solid archives are the type of archives that have to unpack all files completely no matter which file is being accessed. No random access available.

> All zip files are not solid archives.

### Zh-Hans

固实压缩包是一种压缩方式，后一个文件需要依赖前一个文件的数据，因此访问任意一个文件都需要将这个文件之前的所有文件解压缩，因此不支持随机访问，速度很慢.

> ZIP 都不是固实压缩包.

## How to solve it?

### EN

Please repack your solid archives into regular archives. 

You can pack your images into `.zip` files, which are never to be the solid archives.

If you are going to pack them into `.rar` or `.7z` files, please check the options in your compress software to make sure that you are not going to build solid archives.

### Zh-Hans

请重新对您的压缩文件进行打包.

您可以打包成 `.zip` 格式，此格式都不是固实压缩包.

如果您准备打包成 `.rar` 或 `.7z`，请确认您在打包时没有勾选固实压缩包选项.

