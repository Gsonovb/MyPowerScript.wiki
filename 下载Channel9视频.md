[下载脚本](https://github.com/Gsonovb/MyPowerScript/raw/master/Channel9/channel9download.ps1)

这个脚本用来下载 Channel9 上的系列视频。

使用前需要修改视频页面的起始连接，可以多个。 视频会按照 系列名称\视频标题 来保存
$urls=("https://channel9.msdn.com/Series/IntroToAD") 

设置下载字幕的语言
$langs = ("en","zh-cn")

是否覆盖现有文件
$overwrite = $false

视频质量
$Quality = ("HIGH","MID","LOW")

视频类型
$VideoType = ("MP4","WMV")



此脚本依赖一下资源

HtmlAgilityPack （如果没有此文件则通过脚本下载）
DownloadNuGetPackage.psm1
ConvertVTTtoSRT.ps1