CI - используется только для линукса и мака<br>
Appveyor - для винды.<br>

Указывается текущая ветка для сборки<br>
Build<br>
Before build script<br>
PS<br>
dotnet restore<br>
nuget restore<br>

xUnitTest - зашло нормально для тестирования модели.<br>

## Video
https://www.youtube.com/watch?v=w2gb5yGsuIg<br>
https://www.youtube.com/watch?v=3zwmmpSTXx4<br>
и всё, что дальше

# Автоматическа публикация в NuGet

Сбор файла пакета в VS<br>
http://qaru.site/questions/4544256/nuget-assembly-outside-lib-folder-aspnet-copy-or-move-the-file<br>
http://qaru.site/questions/159741/nuget-assembly-outside-lib-folder<br>
nuget pack simple.csproj -IncludeReferencedProjects<br>
_найти способ указать автора, версию, описание_<br>
## Непосредственная публикация<br>
nuget push <name.nupkg> -ApiKey <ApiKey.> -Source https://ci.appveyor.com/nuget/.../api/v2/package<br>
_ artifact: /.*\.nupkg/_ - проверить как работать с этим фильтром<br>
Сбор пакета по проекту<br>
c:\WORK\Model\Network> c:\Users\tessa\.nuget\packages\nuget.exe\3.4.3\build\native\NuGet.exe pack 
Network\Network.csproj -IncludeReferencedProjects<br>

## Дополнительная информация<br>
Использование NuGet. Часть 3 – Создаем установочный пакет<br>
https://andrey.moveax.ru/post/tools-nuget-part3-creating-package<br>


