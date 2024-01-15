## EN

### How much bookshelf items can I add ?

TL;DR: 1000.

UWPs do not have permission to access your entire disk. They can only access files that you provide through the file / folder pick-up dialog. Then UWPs maintain access to these files by generating a bunch of IDs for them and storing these IDs into a list called **Future access list**.

Microsoft limits the count of items in this list to 1000. For more information, please read this [document](https://learn.microsoft.com/en-us/uwp/api/windows.storage.accesscache.storageitemaccesslist?view=winrt-22621#remarks).

For now, you can circumvent this limit by moving your numerous directories into a single directory then add this top directory to the bookshelf. Or just avoid adding too many directories.

In the future, I may add the support for full local file access to overcome this limitation.

### Can Subfolders be Accessed?

Yes, but you need to obtain the Premium version and enable the option in the settings.

## JPN

### 本棚にいくつのアイテムを追加できますか？

要約：1000 個。

UWP は、あなたのディスク全体にアクセスする権限がありません。ファイル/フォルダー選択ダイアログを通じて提供されたファイルのみにアクセスできます。その後、UWP はこれらのファイルのために一連の ID を生成し、これらの ID を**将来のアクセスリスト**と呼ばれるリストに保存して、これらのファイルへのアクセスを維持します。

マイクロソフトはこのリストのアイテム数を 1000 個に制限しています。詳細は、この[ドキュメント](https://learn.microsoft.com/en-us/uwp/api/windows.storage.accesscache.storageitemaccesslist?view=winrt-22621#remarks)をご覧ください。

現在、多数のディレクトリを1つのディレクトリに移動して、そのトップディレクトリを本棚に追加することで、この制限を回避できます。あるいは、あまり多くのディレクトリを追加しないようにしてください。

将来的には、この制限を克服するために、完全なローカルファイルへのアクセスをサポートすることを検討しています。

### サブフォルダーにアクセスできますか？

できますが、完全版を取得し、設定でオプションを有効にする必要があります。

## CHS

### 书架中可以添加多少个目录？

1000 个.

UWP 没有全盘访问权限，默认情况下只能访问用户通过文件选择器选择的文件和文件夹. UWP 通过将用户提供的文件存入到一个叫做 **Future access list** 的列表中来保证程序之后可以访问到这些文件.

微软将这个列表的数量限制在了 1000，因此书架最大只能添加 1000 个目录，您可以读取[这里](https://learn.microsoft.com/zh-cn/uwp/api/windows.storage.accesscache.storageitemaccesslist?view=winrt-22621#remarks)的文档来查看详情.

当前，您可以将您的一大坨文件夹放在同一个文件夹中当作子文件夹，然后将父文件夹添加到书架，或者干脆不要添加太多目录进去，看多少添多少.

之后，我可能会添加全盘访问来规避这个限制.

### 能否访问子文件夹？

可以，但需要您取得完整版，并在设置中开启选项.

## CHT

### 我可以添加多少書架項目？

1000 個.

UWP 應用沒有權限訪問您的整個磁碟。它們只能訪問您透過檔案/資料夾選擇對話框提供的檔案。然後，UWP 會將這些檔案儲存到一個名為 **Future access list** 的列表中，以維持對這些檔案的存取。

微軟將此列表中的項目數量限制為 1000 個。要瞭解更多資訊，請閱讀這篇[文件](https://learn.microsoft.com/en-us/uwp/api/windows.storage.accesscache.storageitemaccesslist?view=winrt-22621#remarks)。

目前，您可以透過將眾多目錄合併到一個單獨的目錄中，然後將這個頂級目錄添加到書架來規避這個限制。或者儘量避免添加太多目錄。

將來，我可能會添加對完整本地檔案存取的支持，以克服這個限制。

### 是否能夠訪問子資料夾？

可以，但您需要取得完整版，並在設定中開啟選項。