[下载脚本](https://github.com/Gsonovb/MyPowerScript/raw/master/DownloadNuGetPackage.psm1)

这个脚本用来获取 NuGet Gallery 组件包，并返回要加载的类库文件路径。

## 参数
* PackageName
    要安装包的名称
* nugetUrl
    程序的下载连接
* WorkingDirectory
    工作文件夹 用于保存下载程序包的位置
* Force
    指示是否强制更新 Nuget 文件
* NetVersion
    返回 对应 .NET 版本的类库 

## 使用方法


    Import-Module .\DownloadNuGetPackage.psm1
    DownloadNuGetPackage -PackageName "HtmlAgilityPack" 
    DownloadNuGetPackage -PackageName "HtmlAgilityPack" -NetVersion Net40 -WorkingDirectory "g:\temp" -Force