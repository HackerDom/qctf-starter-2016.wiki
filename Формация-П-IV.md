# Формация П IV

* **Категория**: Web
* **Стоимость**: 500
* **Автор идеи**: Артур Лисс
* **Автор реализации**: Александр Борзунов
* [Репозиторий](https://github.com/HackerDom/qctf-starter-2016/tree/master/tasks/search-engine)

## Условие

Формация П использует *собственный поисковик*, каждому пользователю которого выделяется личная база данных. Поисковик работает во внутренней сети формации.

Недавно произошла утечка [части исходного кода](https://github.com/HackerDom/qctf-starter-2016/blob/master/tasks/search-engine/search-engine/src.zip?raw=true) поисковика. Узнайте пароль пользователя Minister в этой сети.

## Решение

В условии дана ссылка на простейший поисковик, построенный на движке [Elasticsearch](https://en.wikipedia.org/wiki/Elasticsearch). Если зарегистрироваться в нём, станет доступно две функции: проиндексировать небольшую часть Интернета, начиная с введённого URL (уходя от него не дальше, чем на расстояние в две ссылки), и найти в проиндексированных страницах определённые слова с помощью русскоязычного [полнотекстового поиска](https://ru.wikipedia.org/wiki/%D0%9F%D0%BE%D0%BB%D0%BD%D0%BE%D1%82%D0%B5%D0%BA%D1%81%D1%82%D0%BE%D0%B2%D1%8B%D0%B9_%D0%BF%D0%BE%D0%B8%D1%81%D0%BA).

В архиве с исходниками посмотрим, как устроена аутентификация в самом поисковике. За процесс входа на сайт отвечает функция `login_submit` в файле [search_engine/front/auth.py](https://github.com/HackerDom/qctf-starter-2016/blob/master/tasks/search-engine/search-engine/search_engine/front/auth.py#L19):

```python
@app.route('/login', methods=['POST'])
def login_submit():
    ...

    response = requests.get(urljoin(settings.AUTH_SERVICE_URI, '/login/' + username))
    if not response.ok:
        flash('Сервис аутентификации недоступен', 'error')
        return redirect(url_for('index'))

    user = response.json()
    if 'error' in user or request.form['password'] != user['password']:
        flash('Неправильный логин или пароль', 'error')
        return redirect(url_for('index'))

    ...
```

Константе `AUTH_SERVICE_URI` в файле [search_engine/settings/production.py](https://github.com/HackerDom/qctf-starter-2016/blob/master/tasks/search-engine/search-engine/search_engine/settings/production.py) присвоено значение `http://auth.local`. Получается, при входе на сайт выполняется запрос по адресу `http://auth.local/login/username`, где `username` &mdash; введёное имя пользователя. Аналогично, при регистрации выполняется другой запрос по адресу `http://auth.local/register`.

Так как в Интернете доменов `.local` не существует, ясно, что это домен какого-то ресурса внутренней сети, отвечающего за аутентификацию. Именно оттуда мы получим пароль пользователя Minister (с ним можно будет залогиниться и в сам поисковик).

Рассмотрим процесс аутентификации подробнее. Запрос выполняется с помощью популярной библиотеки [requests](http://docs.python-requests.org/), после чего у объекта, представляющего ответ сервера, вызывается метод [.json()](http://docs.python-requests.org/en/master/user/quickstart/#json-response-content), который декодирует содержимое страницы как [JSON](https://ru.wikipedia.org/wiki/JSON)-документ. Если при аутентификации не произошло ошибки, документ содержит поле `password` с паролем пользователя, который в дальнейшем сравнивается со строкой, введённой в форме авторизации.

Так, если мы получим содержимое страницы http://auth.local/login/Minister, мы получим JSON-документ, в котором будет пароль искомого пользователя. Чтобы его получить, можно воспользоваться функцией индексации страниц в поисковике. Давайте с помощью формы на главной странице проиндексируем страницу с нужным URL, а затем сделаем поиск по строке `password`, чтобы посмотреть в поисковой выдаче фрагмент искомого документа.

Однако, если сразу вставить такой URL в поисковую строку, мы получим сообщение &laquo;Запрещено индексировать ресурсы внутренней сети&raquo;.

Эта проверка реализована в файле [search_engine/front/profile.py](https://github.com/HackerDom/qctf-starter-2016/blob/master/tasks/search-engine/search-engine/search_engine/front/profile.py#L45):

```python
if '.local' in url:
    flash('Запрещено индексировать ресурсы внутренней сети')
    return redirect(url_for('index'))
```

Легко заметить, что она реализована с ошибками. Во-первых, она выполняется только по отношению к URL, с которого начинается индексация. Можно сделать пост в социальной сети со ссылкой на http://auth.local/login/Minister или создать следующую HTML-страничку:

```html
<a href="http://auth.local/login/Minister">Link</a>
```

Тогда, если начать индексацию с этого поста или странички, поисковый робот обработает ссылку http://auth.local/login/Minister уже без выполнения проверки.

Во-вторых, проверка не учитывает, что URL не чувствителен к регистру, поэтому можно сразу в форму ввести строку http://auth.LOCAL/login/Minister и в поисковой выдаче получить содержимое страницы. Обнаружив одну из этих ошибок, несложно получить пароль.

Искомый пароль: `QCTF_Ha_Ha_Hackers_Cant_Invade_In_Out_Network`
