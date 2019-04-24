## Как правильно оформить Open Source проект в github
https://habr.com/ru/post/341166/

## 15 советов по работе с Github
https://itnan.ru/post.php?c=1&p=359246

## Введение в GitHub от разработчика
https://techrocks.ru/2018/07/02/introduction-to-github/

## Версионирование
https://semver.org/lang/ru<br>

## Журнал изменений
https://keepachangelog.com/ru/1.0.0/

**Статьи с примерами** <br>
https://blog.popstas.ru/blog/2016/03/06/changelog-dot-md-generate-from-git-conventions/<br>
https://github.com/github-changelog-generator/github-changelog-generator/edit/master/CHANGELOG.md<br>


## Документирование
**Документирование кода с помощью XML-комментариев**<br>
https://docs.microsoft.com/ru-ru/dotnet/csharp/codedoc

## Релизы
https://habr.com/ru/post/185444/

## TDD
общий подход <br>
https://habr.com/ru/post/82842/<br>
***почитать дополнительно**<br>
**Вопрос***: Как узнать какой код уже протестирован?<br>
_Покрытие кода тестами можно проверить с помощью различных утилит. Для начала могу посоветовать [PartCover](https://sourceforge.net/projects/partcover/)._<br>

**Вопрос:** Как же мне протестировать взаимодействие с базой данных, работу с SMTP-сервером или файловой системой?<br>
Действительно, тестировать это нужно. Но это делается не модульными тестами. Потому что модульные тесты должны проходить быстро и не зависеть от внешних источников. Иначе вы будете запускать их раз в неделю. Более подробно об этом написано в статье [«Эффективный модульный тест»](https://blog.byndyu.ru/2009/04/blog-post.html).<br>

Вообще, тесты находятся в отдельной библиотеке и компилируются в .dll файл. Эти тесты можно запускать разными способами:
1. У xUnit-а есть консоль для запуска тестов и GUI. Оба приложения на вход принимают .dll с тестами.
2. Плагин к Visual Studio. Например, очень удобно использовать ReSharper.<br>
Ага, плюс для VS есть еще TestDriven.NET<br>


(общий подход. пример для питона - unittest)<br>
https://www.youtube.com/watch?v=ptssYZR4kus

(см отдельную страницу)



