## EN

### Does it support webp or avif ?

Yes, please refer to the related documents for more information.

### How to zoom in on an image?

You can use a pinch gesture, Ctrl + mouse wheel, or double-click the image to zoom in.

### What is a solid archive, and why is it no longer supported by Rulia?

A solid archive is a type of compressed file that uses a special method to compress data for the compression efficiency.

When reading this type of archive, accessing a specific file requires decompressing all preceding files, making the process very slow. This inability to quickly access specific files is why Rulia no longer supports it (e.g., jumping directly to page 30 can be very slow).

Comic images are usually in formats like JPEG, which are already compressed, so putting them in a solid archive does not provide significant additional compression and only worsens the user experience. From experience, comic files are not commonly stored in solid archives.

### Can I open a specific folder?

Yes, you can. Simply drag the folder into the Rulia interface, and Rulia will ask whether you want to open this folder or add it to the bookshelf.

### How do I add multiple folders to the bookshelf at once?

Select all the folders you want to add and drag them into the Rulia interface. Due to UWP limitations, it is not possible to use a file picker to select multiple folders, so this is the only available method.

### How much bookshelf items can I add ?

TL;DR: 1000.

UWPs do not have permission to access your entire disk. They can only access files that you provide through the file / folder pick-up dialog. Then UWPs maintain access to these files by generating a bunch of IDs for them and storing these IDs into a list called **Future access list**.

Microsoft limits the count of items in this list to 1000. For more information, please read this [document](https://learn.microsoft.com/en-us/uwp/api/windows.storage.accesscache.storageitemaccesslist?view=winrt-22621#remarks).

For now, you can circumvent this limit by moving your numerous directories into a single directory then add this top directory to the bookshelf. Or just avoid adding too many directories.

In the future, I may add the support for full local file access to overcome this limitation.

## JPN

### WebP または AVIF に対応していますか？

はい、詳細については関連ドキュメントをご覧ください。

### 画像を拡大する方法は？

ピンチインジェスチャ、Ctrl + マウスホイール、または画像をダブルクリックすると拡大できます。

### 固有圧縮パックとは何ですか、そしてなぜ Rulia ではもうサポートされなくなったのですか？

固有圧縮パックは、特殊な方法でデータを圧縮する圧縮ファイルで、圧縮効果を高めることを目的としています。

この種の圧縮ファイルを読む際に、特定のファイルにアクセスするためには、そのファイルの前にあるすべてのファイルを解凍する必要があり、この過程は非常に遅くなります。そのため、特定のファイルを迅速にアクセスできないという理由で、Rulia ではサポートされなくなりました（例えば、突然30ページ目に移動する場合、非常に遅くなります）。

漫画の画像は通常 JPEG のような圧縮形式であり、圧縮パック内に入れても追加の圧縮余地がほとんどありません。固有圧縮パックを使用すると使用体験が低下するだけです。経験上、漫画ファイルは固有圧縮パックを使用することはあまりありません。

### 特定のフォルダを開くことはできますか？

はい、できます。フォルダを Rulia のインターフェースにドラッグすると、Rulia はそのフォルダを開くか、本棚に追加するかを尋ねてきます。

### 本棚に複数のフォルダを一括で追加するにはどうすればいいですか？

追加したいすべてのフォルダを選択して Rulia のインターフェースにドラッグしてください。UWP の制限により、ファイルピッカーを使用して複数のフォルダを選択することはできないため、現在はこの方法のみが使用可能です。

### 本棚にいくつのアイテムを追加できますか？

要約：1000 個。

UWP は、あなたのディスク全体にアクセスする権限がありません。ファイル/フォルダー選択ダイアログを通じて提供されたファイルのみにアクセスできます。その後、UWP はこれらのファイルのために一連の ID を生成し、これらの ID を**将来のアクセスリスト**と呼ばれるリストに保存して、これらのファイルへのアクセスを維持します。

マイクロソフトはこのリストのアイテム数を 1000 個に制限しています。詳細は、この[ドキュメント](https://learn.microsoft.com/en-us/uwp/api/windows.storage.accesscache.storageitemaccesslist?view=winrt-22621#remarks)をご覧ください。

現在、多数のディレクトリを1つのディレクトリに移動して、そのトップディレクトリを本棚に追加することで、この制限を回避できます。あるいは、あまり多くのディレクトリを追加しないようにしてください。

将来的には、この制限を克服するために、完全なローカルファイルへのアクセスをサポートすることを検討しています。

## CHS

### 如何放大图片？

双指放大手势、Ctrl + 鼠标滚轮、双击图片均可执行放大操作.

### 是否支持 WebP 或 AVIF 格式？

是的，请参阅相关文档以获取更多信息.

### 什么是固实压缩包，为什么 Rulia 后来不支持了？

固实压缩包是一种使用特殊方式压缩数据的压缩包，目的是为了增强压缩效果.

这种压缩包在读取时，如果要访问某个文件，需要将这个文件之前的所有文件都进行解压缩，这个过程十分缓慢，因此无法快速访问到特定的文件，这就是 Rulia 不再支持它的原因（比如要突然跳转到第 30 页，会非常缓慢）.

漫画图片一般都是 JPEG 这样的压缩格式，因此放在压缩包内本身就没有更多的压缩余地，使用固实压缩包只会更加降低使用体验；以经验来看，漫画文件并不太使用固实压缩包.

### 我可以打开某个文件夹吗？

可以，请将文件夹拖入到 Rulia 界面中，Rulia 会询问您是打开此文件夹还是将此文件夹放入书架中.

### 如何在书架内批量添加文件夹？

请选择您需要添加的所有文件夹并拖入 Rulia 界面中即可.

因为 UWP 的限制，无法使用文件选择器的方式批量选择文件夹，所以目前只能使用此方式进行.

### 书架中可以添加多少个目录？

1000 个.

UWP 没有全盘访问权限，默认情况下只能访问用户通过文件选择器选择的文件和文件夹. UWP 通过将用户提供的文件存入到一个叫做 **Future access list** 的列表中来保证程序之后可以访问到这些文件.

微软将这个列表的数量限制在了 1000，因此书架最大只能添加 1000 个目录，您可以读取[这里](https://learn.microsoft.com/zh-cn/uwp/api/windows.storage.accesscache.storageitemaccesslist?view=winrt-22621#remarks)的文档来查看详情.

当前，您可以将您的一大坨文件夹放在同一个文件夹中当作子文件夹，然后将父文件夹添加到书架，或者干脆不要添加太多目录进去，看多少添多少.

之后，我可能会添加全盘访问来规避这个限制.

## CHT

### 是否支援 WebP 或 AVIF 檔案？

是的，請參閱相關文檔以獲取更多資訊。

### 如何放大圖像？

可使用雙指放大手勢、Ctrl + 滑鼠滾輪或雙擊圖像來放大。

### 什麼是固實壓縮檔案，為什麼 Rulia 後來不再支援？

固實壓縮檔案是一種使用特殊方式壓縮數據的壓縮檔案，目的是為了增強壓縮效果。

此類壓縮檔案在讀取時，若要訪問其中某個檔案，需要先解壓縮此檔案之前的所有檔案，這個過程非常緩慢，因此無法快速訪問特定檔案，這也是 Rulia 不再支持它的原因（例如，要突然跳轉到第 30 頁，會非常緩慢）。

漫畫圖片一般為 JPEG 等壓縮格式，放入壓縮包中並無額外壓縮空間，使用固實壓縮反而會降低使用體驗。從經驗來看，漫畫文件通常不會使用固實壓縮。

### 我可以打開某個資料夾嗎？

可以，請將資料夾拖入 Rulia 介面，Rulia 會詢問您是要打開此資料夾還是將其放入書架中。

### 如何在書架內批量添加資料夾？

請選擇您需要添加的所有資料夾並拖入 Rulia 介面即可。由於 UWP 的限制，無法使用文件選擇器批量選擇資料夾，所以目前只能使用此方法。

### 我可以添加多少書架項目？

1000 個.

UWP 應用沒有權限訪問您的整個磁碟。它們只能訪問您透過檔案/資料夾選擇對話框提供的檔案。然後，UWP 會將這些檔案儲存到一個名為 **Future access list** 的列表中，以維持對這些檔案的存取。

微軟將此列表中的項目數量限制為 1000 個。要瞭解更多資訊，請閱讀這篇[文件](https://learn.microsoft.com/en-us/uwp/api/windows.storage.accesscache.storageitemaccesslist?view=winrt-22621#remarks)。

目前，您可以透過將眾多目錄合併到一個單獨的目錄中，然後將這個頂級目錄添加到書架來規避這個限制。或者儘量避免添加太多目錄。

將來，我可能會添加對完整本地檔案存取的支持，以克服這個限制。
