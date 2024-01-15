## EN

### How much bookshelf items can I add ?

TL;DR: 1000.

UWPs do not have permission to access your entire disk. They can only access files that you provide through the file / folder pick-up dialog. Then UWPs maintain access to these files by generating a bunch of IDs for them and storing these IDs into a list called **Future access list**.

Microsoft limits the count of items in this list to 1000. For more information, please read this [document](https://learn.microsoft.com/en-us/uwp/api/windows.storage.accesscache.storageitemaccesslist?view=winrt-22621#remarks).

For now, you can circumvent this limit by moving your numerous directories into a single directory then add this top directory to the bookshelf. Or just avoid adding too many directories.

In the future, I may add the support for full local file access to overcome this limitation.

## CHS

### 书架中可以添加多少个目录？

1000 个.

UWP 没有全盘访问权限，默认情况下只能访问用户通过文件选择器选择的文件和文件夹. UWP 通过将用户提供的文件存入到一个叫做 **Future access list** 的列表中来保证程序之后可以访问到这些文件.

微软将这个列表的数量限制在了 1000，因此书架最大只能添加 1000 个目录，您可以读取[这里](https://learn.microsoft.com/zh-cn/uwp/api/windows.storage.accesscache.storageitemaccesslist?view=winrt-22621#remarks)的文档来查看详情.

当前，您可以将您的一大坨文件夹放在同一个文件夹中当作子文件夹，然后将父文件夹添加到书架，或者干脆不要添加太多目录进去，看多少添多少.

之后，我可能会添加全盘访问来规避这个限制.