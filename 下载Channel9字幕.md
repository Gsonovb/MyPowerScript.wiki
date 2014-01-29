[下载 Channel9 字幕.ps1](https://github.com/Gsonovb/MyPowerScript/blob/master/%E4%B8%8B%E8%BD%BD%20Channel9%20%E5%AD%97%E5%B9%95.ps1)

用来下载Channel9上课程系列视频中的字幕文件，格式是WebVTT。

在使用之前，你需要先修改下载地址和语言,
如Building Web Apps with ASP.NET Jump Start Series
网址为 http://channel9.msdn.com/Series/Dev-ASP-MVC4-WebApps

语言
英文为"en" （不能使用"en-us" ，提示404）
简体中文为“zh-cn"

注意：如果指定语言不存在（404），则会提示无法下载。不是所有视频都会有非英文字幕的。

    PowerShell
    $url= New-Object "System.Uri" "http://channel9.msdn.com/Series/Dev-ASP-MVC4-WebApps" 
    
    #en >> English 
    $lang="en"

关于格式说明

下载之后的格式是WebVTT的，可以配合HTML5使用。对于其他播放器，可能需要转换成其他格式。
可以通过 我写的转换脚本 [转换VTT到SRT.ps1](ConvertVTTtoSRT) 转换成SRT格式。

这个脚本也发布到这里 http://gallery.technet.microsoft.com/scriptcenter/Channel9-d2712395