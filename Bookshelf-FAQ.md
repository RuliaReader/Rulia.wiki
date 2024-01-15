# EN

## How much bookshelf items can I add ?

TL;DR: 1000.

UWPs do not have permission to access your entire disk. They can only access files that you provide through the file / folder pick-up dialog. Then UWPs maintain access to these files by generating a bunch of IDs for them and storing these IDs into a list called **Future access list**.

Microsoft limits the count of items in this list to 1000. For more information, please read this [document](https://learn.microsoft.com/en-us/uwp/api/windows.storage.accesscache.storageitemaccesslist?view=winrt-22621#remarks).

For now, you can circumvent this limit by moving your numerous directories into a single directory then add this top directory to the bookshelf. Or just avoid adding too many directories.

In the future, I may add the support for full local file access to overcome this limitation.