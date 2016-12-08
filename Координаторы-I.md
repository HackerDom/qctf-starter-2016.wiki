# Координаторы I

* **Категория**: Stegano
* **Стоимость**: 200
* **Автор идеи**: Максим Пивко
* **Автор реализации**: Максим Пивко
* [Репозиторий](https://github.com/HackerDom/qctf-starter-2016/tree/master/tasks/gitart)

## Условие
Licorice — псевдоним известного киберпреступника из формации Координаторов. Нашему сотруднику удалось получить доступ к приватному хранилищу кода, написанного Licorice в ходе подготовки очередного преступления. Спустя некоторое время после того, как мы выкачали данные, хранилище было ликвидировано. Разберитесь, почему Licorice предпочёл избавиться от хранилища.

[Архив](https://github.com/HackerDom/qctf-starter-2016/blob/master/tasks/gitart/sample.zip?raw=true)

## Решение

В этой задаче участникам был дан архив.

Распакуем его и посмотрим, что же есть внутри:
* Файл `54e96209faf85710ebcc.png`
* Папка `.git`

Сначала посмотрим на картинку. Это скриншот профиля пользователя на сайте github.com

![Screenshot](https://github.com/HackerDom/qctf-starter-2016/blob/master/tasks/gitart/analysis_pictures/54e96209faf85710ebcc.png?raw=true)

Если изучить изображение внимательнее, то можно увидеть на диаграмме коммитов схематичное изображение орла.

![Screenshot](https://github.com/HackerDom/qctf-starter-2016/blob/master/tasks/gitart/analysis_pictures/54e96209faf85710ebcc_crop_1.png?raw=true)

![Screenshot](https://github.com/HackerDom/qctf-starter-2016/blob/master/tasks/gitart/analysis_pictures/54e96209faf85710ebcc_crop_2.png?raw=true)

Вспомним, что в архиве есть не только изображение, но ещё и папка `.git`. Это заставляет нас предположить, что содержимое выданного архива - git-репозиторий. Можно, например, выполнить команду `git status`, чтобы убедиться в этом.
Разумно попробовать посмотреть на выданный репозиторий на github.com, т.к. возможно, его коммиты тоже выстроятся в осмысленную фигуру на диаграмме, как на картинке.

Выполнив команду `git log` мы можем узнать, что автором коммитов в выданном репозитории является `John Doe` с email адресом `licorice@coordinator.form`
Найти его на github.com не удается, поэтому разумно предположить, что он является вымышленным персонажем.
Это значит, что придется добавить этот репозиторий в какой-либо другой профиль, к которому мы имеем доступ. Например, можно использовать личный аккаунт на github или создать новый, если его ещё нет.

Для начала стоит понять, как формируется диаграмма. Для этого зайдем в любой профиль на github.com и перейдем по ссылке [Learn how we count contributions](https://help.github.com/articles/why-are-my-contributions-not-showing-up-on-my-profile/), находящейся под диаграммой. На этой странице мы можем узнать, что на диаграмме учитываются только коммиты, автором которых является владелец профиля, на котором изображена диаграмма. Это значит, что нам придется поменять автора коммитов, чтобы увидеть их на диаграмме.

Поищем в гугле способ это сделать. Среди первых страниц в поисковой выдаче по запросу "how to change author of git commits" окажется [страница с подробной инструкцией от github](https://help.github.com/articles/changing-author-info/).

Наша ситуация лишь немного отличается от описанной в инструкции: нам не нужно клонировать удаленный репозиторий, наш репозиторий расположен локально на нашем компьютере. Мы можем сразу же применить приведенный в инструкции скрипт, присвоив в `OLD_EMAIL` значение `licorice@coordinator.form`, уже найденное с помощью команды `git log`, а в `CORRECT_NAME` и `CORRECT_EMAIL` имя и email своего аккаунта на github.

    #!/bin/sh

    git filter-branch --env-filter '
    OLD_EMAIL="your-old-email@example.com"
    CORRECT_NAME="Your Correct Name"
    CORRECT_EMAIL="your-correct-email@example.com"
    if [ "$GIT_COMMITTER_EMAIL" = "$OLD_EMAIL" ]
    then
        export GIT_COMMITTER_NAME="$CORRECT_NAME"
        export GIT_COMMITTER_EMAIL="$CORRECT_EMAIL"
    fi
    if [ "$GIT_AUTHOR_EMAIL" = "$OLD_EMAIL" ]
    then
        export GIT_AUTHOR_NAME="$CORRECT_NAME"
        export GIT_AUTHOR_EMAIL="$CORRECT_EMAIL"
    fi
    ' --tag-name-filter cat -- --branches --tags

Запустим скрипт, дождемся его завершения и проверим результат: снова выполним команду `git log`. На этот раз автором коммитов будем уже мы сами.

Остается создать репозиторий в своем аккаунте на гитхабе, в который мы загрузим локальный исправленный репозиторий.
Добавим этот удаленный репозиторий в наш локальный, заменив `account_name` и `repo_name` на имя аккаунта и репозитория соотвественно:

    git remote add origin git@github.com:account_name/repo_name.git

И отправим содержимое репозитория на сервер:
    
    git push -u origin master

Заходим в свой профиль на github и видим флаг. Он будет расположен в 2015-2016 годах и в 2001 на случай, если личные коммиты в 2016 году помешают увидеть флаг.

![Solution](https://github.com/HackerDom/qctf-starter-2016/blob/master/tasks/gitart/analysis_pictures/solution.png?raw=true)

Удаляем репозиторий, чтобы случайно не раскрыть решение тем, кто ещё не успел решить задание.