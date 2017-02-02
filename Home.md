# Cources - writing lectures

## 1. Список лекций

### 1.1. Обновление информации

Чтобы отредактировать лекцию, надо изменить:
* конфигурацию темы в `dev\pug\lectures\themes`
* саму лекцию в `dev\pug\pages`

#### Пример

Конфигурация темы в `dev\pug\lectures\themes\html-basics.pug`

```
-
    var htmlBasics = {
        page: 'html-basics',
        href: 'html-basics.html',
        title: 'Основы HTML',
        tech: ['html'],
        subthemes: {
            structure: {
                title: 'Структура HTML документа',
                href: 'structure'
            },
            semantics: {
                title: 'Семантика верхнего уровня. Блочные теги.',
                href: 'semantics'
            }
        }
    }

```

**htmlBasics** - название переменной. Используется в списке лекций `dev\pug\lectures\lectures-list.pug` и на странице лекции 
`dev\pug\pages\html-basics.pug`

**page: 'html-basics'** - служебное название страницы. Используется в проверках на текущую страницу.

**href: 'html-basics.html'** - адрес страницы. Используется в списке лекций.

**title: 'Основы HTML'** - название темы

**tech: ['html']** - список технологий, по которым можно отфильтровать тему. Рекомендуется указывать от 1 до 3 технологий. Возможные варианты см в `dev\pug\lectures\lectures-list.pug` 

**subthemes** - подтемы. Формат хеша нужен для удобного обращения к названию подтем из страницы лекции (например, для заголовков)

**title** - название подтемы

**href** - айдишник подтемы. Используется в списке лекций в ссылках-якорях, на странице темы в качестве айдишников для слайдов.

### 1.2. Ссылки, якоря

В списке лекций ссылки-якоря создаются автоматически, на основании конфигурации темы.
На странице лекции айдишники нужно проставлять вручную. 
Не у каждого слайда должен быть айдишник.

#### Пример

На странице лекции инклюдится конфигурация. Создаются служебные переменные для более универсального доступа (не нужно помнить, что на данной странице конфигурация лежит именно в htmlBasics):

```
block layout-settings
    include ../lectures/themes/html-basics.pug
    - var conf = htmlBasics;
    - var pageTitle = conf.title;
    - var pageType = 'lecture'
    - var currentPage = conf.page;
    - var subthemes = conf.subthemes;
```

Далее в теле страницы инклюдятся миксины. 

```
block main
    include ../base/mixins/mixin-slides.pug
    main.main
        .slides-wrap
            //- Этот слайд с айдишником, на него можно ссылаться
            .slide(id=subthemes.structure.href)
                h2.h2.-subtheme-h= subthemes.structure.title

            //- Этот слайд без айдишника. Он служебный, т.к. на первый все не помещается в режиме лекций.
            //- Заголовок этого слайда виден только в режиме слайдов
            .slide
                h2.h2.-subtheme-h.-visible-on-slide= subthemes.structure.title
                    
```

## 2. Режимы лейаута

Есть два режима: 
* обычный (для чтения, виден сразу при загрузки страницы)
* режим слайдов (для проведения лекций на стажировке)

### 2.1. Блоки, которые скрыты в **режиме слайдов**

Чтобы скрыть блок **режиме слайдов**, используйте класс 

```
-hidden-on-slide
```

#### Пример

```
.-hidden-on-slide
    span Этот блок скрыт в режиме слайдов
```

### 2.2. Блоки, которые видны только в **режиме слайдов**

Чтобы скрыть блок в обычном режиме, но отобразить в **режиме слайдов**, используйте класс 

```
-visible-on-slide
```

#### Пример

```
.-visible-on-slide
    span Этот блок виден только в режиме слайдов
```

### 2.3. Стартовый слайд

Есть специальный миксин для первого слайда.

```
+main-slide(pageTitle, 'Имена авторов лекции')
```

В **обычном режиме** выводится только название лекции в виде заголовка первого уровня.
В **режиме лекций** выводится полноценный слайд (см. пример)

#### Пример
```
block main
    include ../base/mixins/mixin-slides.pug
    main.main
        .slides-wrap
            +main-slide(pageTitle, 'Света Шарипова')
```
Обычный режим
![](http://image.prntscr.com/image/afa791d428894454a68aa1b8b54b53d8.png)

Режим лекций
![](http://image.prntscr.com/image/1ffe2e6ce30347518a12b53b35662f1c.png)

### Центрированный блок на слайде

Модификаторы  центрируют блок в режиме слайдов .-centered (60% ширины) и .-centered-wide (80%). В обычном режиме - 100%.

```
.slide(id=subthemes.structure.href)
    h2.h2.-subtheme-h= subthemes.structure.title
    .-centered
        +code('html').
```

### Большой отступ

Модификатор .-pushed-down добавляет в обычном режиме большой margin-top, в режиме слайдов - небольшой margin-top. Можно применять прямо ко слайду:

```
.slide.-pushed-down
```

## 3. Режим слайдов

### 3.1. Заголовки

Для заголовков лекций используется модификатор:
```
-subtheme-h
```

У каждого слайда должен быть свой заголовок.

#### Пример

```
.slide
     h2.h2.-subtheme-h.-visible-on-slide= subthemes.structure.title
```

### 3.1. Навигация

На каждом слайде указаны номер текущего слайда и общее количество слайдов.
Навигация осужествляется по нажатию на кнопки, прокрутки колесиком мыши, с помощью клавиатуры.

##### Навигация с помощью клавиатуры
Следующий слайд: space / right arrow / tab / enter
Предыдущий слайд: left arrow / esc / backspace
Первый слайд: home

### 3.1. Особенности верстки: высота, размер шрифта

Каждый слайд занимает 100% высоты и ширины окна браузера.
Размер шрифта зависит от высоты окна браузера (vh).

### 3.1. Две колонки

В **режиме слайдов**

```
.slide
    h2.h2.-subtheme-h В режиме слайдов тут будет 2 колонки
    .slide__cols
        .slide__col
            //- контент первой колонки
        .slide__col
            //- контент второй колонки
```

#### Пример

В обычном режиме колонки - простые блоки
![](http://image.prntscr.com/image/c241f1ad709442df9bc69133be38bdce.png)

В режиме слайдов:
![](http://image.prntscr.com/image/4be5d38d781f4707a718e519e0ce9dcd.png)


## 4. Codepen iframes

Рекомендуется дублировать код в блоках с подстветкой синтаксиса, т.к. в режиме слайдов код на кодпене выглядит не очень хорошо.

#### Как добавить?

Зайти на codepen, нажать "Embed", выбрать светлую тему, выбрать, какие вкладки будут показываться и скопировать тег `<p>`

![](http://image.prntscr.com/image/87427000936e478c97edcb333d4497be.png)

Далее воспользоваться одним из миксинов

### 4.1. Добавить кодпен и для **обычного режима** и для **режима слайдов**

```
+codepen()
     <p data-height="300" data-theme-id="light" data-slug-hash="dOQZyp" data-default-tab="result" data-user="HTML5-Noveo-SU" data-embed-version="2" data-pen-title="Profile theme" class="codepen">See the Pen <a href="http://codepen.io/HTML5-Noveo-SU/pen/dOQZyp/">Profile theme</a> by HTML Five Noveo Software University (<a href="http://codepen.io/HTML5-Noveo-SU">@HTML5-Noveo-SU</a>) on <a href="http://codepen.io">CodePen</a>.</p>
```

Внимание! Если автоматически скопировался тег `<script>`, его нужно удалить.

### 4.2. Добавить кодпен только для **обычного режима**

```
+codepen-article()
     <p data-height="300" data-theme-id="light" data-slug-hash="dOQZyp" data-default-tab="result" data-user="HTML5-Noveo-SU" data-embed-version="2" data-pen-title="Profile theme" class="codepen">See the Pen <a href="http://codepen.io/HTML5-Noveo-SU/pen/dOQZyp/">Profile theme</a> by HTML Five Noveo Software University (<a href="http://codepen.io/HTML5-Noveo-SU">@HTML5-Noveo-SU</a>) on <a href="http://codepen.io">CodePen</a>.</p>
```

### 4.3. Добавить кодпен только для **режима слайдов**

```
+codepen-slide()
    <p data-height="300" data-theme-id="light" data-slug-hash="dOQZyp" data-default-tab="css,result" data-user="HTML5-Noveo-SU" data-embed-version="2" data-pen-title="Profile theme" class="codepen">See the Pen <a href="http://codepen.io/HTML5-Noveo-SU/pen/dOQZyp/">Profile theme</a> by HTML Five Noveo Software University (<a href="http://codepen.io/HTML5-Noveo-SU">@HTML5-Noveo-SU</a>) on <a href="http://codepen.io">CodePen</a>.</p>
```

### 4.4. Особенности стилизации кодпена

Перед загрузкой самого iframe, скрипт изменяет дата-атрибут для высоты кодпена для режима слайдов.
В режиме слайдов базовые размеры кодпена меньше, чем свободное пространство. Чтобы заполнить свободное пространство, он увеличивается с помощью `transform: scale()`, таким образом можно осуществить примелемый размер шрифта без костылей с масштабированием страницы.

## 5. Посдветка синтаксиса

Следует ориентироваться на то, что слайд вмещает 20-24 строки кода. Если нужно показать больше строк, возможно стоит воспользоваться 2 колонками или разбить код на несколько слайдов.

### 5.1. HTML

Escaping происходит автоматически внутри миксина.
```
+code('html').
    <div>Ololo</div>
```

Инлайн (текст черного цвета, жирный):
```
+inline-html()
    <!DOCTYPE html>
```

### 5.2. CSS

```
+code('css').
    .color {
      color: red;
    }
```

### 5.3. Scss

```
+code('css').
    .color {
      color: $red;
    }
```

### 5.4. Pug (jade)

Подсветка понимает только старое название, поэтому передаем 'jade'
```
+code('jade').
    .color(attr="value")
```

### 5.5. JavaScript

```
+code('js').
    var a = function(e) { return e; }
```

## 6. Подсветка консоли

```
+console("C:/", "ololo")
```

![](http://image.prntscr.com/image/14d7b1cc304e477a8d7b50b9a6bd6648.png)


## 7. Блочный текст

### 7.1. Простой параграф

```
+p().
    Простой параграф
```

### 7.2. Зачеркнутый блок

```
+strike-block()
    +code('css').
        .color {
          color: red;
        }
        .color {
          color: red;
        }
```

![](http://image.prntscr.com/image/6f8285cbfc074ad697c1f4cf98159350.png)

### 7.3. Подсказка (блок с обводкой)

```
+hint()
    | Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
```

![](http://image.prntscr.com/image/288ec6afd58c41e8a7a6202c7b516943.png)

### 7.4. Правило (блок с восклицательным знаком)

```
+remember()
    | Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
```

![](http://image.prntscr.com/image/53c2c4ed880f44d0a07e47bffe92eb95.png)

### 7.5. Цитата

Первый аргумент - автор, второй аргумент - список источников, третий аргумент - номер в списке источников (счет начинается с единицы)
```
+blockquote("Somebody", listToRead, 1)
    | Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
```

![](http://image.prntscr.com/image/f8ae637184f643b29e6a0b6c9d2dbfb4.png)

## 8. Строчный текст

### 8.1. Зачеркнутый текст

```
+strike(' strike text ')
```

### 8.2. Жирный без семантического значения

```
+bold-no-sematics(' bold no sematics text ')
```

### 8.3. Жирный со значением "обратите внимание"

```
+bold-sematics-attention(' bold sematics attention text ')
```

### 8.4. Жирный со значением "очень важная информация"

```
+bold-sematics-super-important(' bold sematics super important text ')
```

### 8.5. Курсив без семантического значения

```
+italic-no-sematics(' italic no sematics text ')
```

### 8.6. Курсив со значеним "другая интонация"

```
+italic-sematics-intonation(' italic sematics intonation text ')
```

### 8.7. Курсив со значением "важная информация"

```
+italic-sematics-important(' italic sematics important text ')
```

### 8.8. Миксин First letter capitalize

```
+capitalizeFirst('text')
```

## 9. Ссылки на источники и список полезностей

### 9.1. Оформление списка полезных источников

В блоке с переменными рекомендуется определить переменную со списком источников. Например:

```
  -
      var listToRead = [{
          id: "toRead-1",
          title: "Mozilla Developers Network ",
          href: "https://developer.mozilla.org/ru/docs/Web/HTML"
      }, {
          id: "",
          title: "Udacity",
          href: "https://www.udacity.com/course/building-high-conversion-web-forms--ud890"
      }, {
          id: "",
          title: "CSS Tricks",
          href: "https://css-tricks.com/almanac/properties/u/user-select/"

      }, {
          id: "",
          title: "Can I use",
          href: "http://caniuse.com/#search=h"
      }, {
          id: "",
          title: "github",
          href: "https://github.com/pugjs/pug/issues/1900"
      }, {
          id: "",
          title: "youtube",
          href: "https://www.youtube.com/watch?v=fGqUzrs09vs"
      }, {
          id: "",
          title: "Custom link doesn't have icon",
          href: "custom"
      }, {
          id: "",
          title: "W3C",
          href: "https://www.w3.org/TR/html5/text-level-semantics.html#the-dfn-element"
      }, {
          id: "",
          title: "Simple text",
          href: "#"
      }]
```

На последнем слайде использовать миксин:

```
.slide
    +toRead("Полезные ссылки", listToRead)
```

Вместо заголовка можно передать пустую строку, тогда заголовок не будет выведен.

В зависимости от того, какой адрес у источника, может показываться иконка:

![](http://image.prntscr.com/image/9a4630b6edbf4974889c7c3c03dd5e95.png)

Если адрес не содержит домена из списка, то выведется просто ссылка без иконки. 
Если адрес не указан, выведется просто текст

### 9.2. Ссылка на источник в тексте

```
+p()
    |Номер после этого текста ссылается на источник из списка полезных ссылок
    +link-to-source(listToRead, 1)
```

![](http://image.prntscr.com/image/4d00e36d7fa24b8fa6863819a7197875.png)

## 10. Списки

Для создания списка нужно сначала определить массив пунктов:

```
-
    var simpleList = [
        'First', 'secound'
    ]
```

### 10.1. Простой неупорядоченный список

```
+list("Simple unordered list", simpleList)
```

### 10.2. Простой неупорядоченный список, каждый элемент списка начинается с большой буквы

```
+listCap("Simple unordered list, first letter of each item is capitalized", simpleList)
```

### 10.3. Простой упорядоченный список

```
+listOrd("Simple ordered list", simpleList)
```

### 10.4. Простой упорядоченный список, каждый элемент списка начинается с большой буквы

```
+listOrdCap("Simple ordered list, first letter of each item is capitalized", simpleList)
```

![](http://image.prntscr.com/image/6cadbfc72aa545deb9d811e6e7cdc7d2.png)

## 11. Gif

Миксин для гифки позволяет добавить элемент управления (возможность запустить когда нужно, остановить и перезапустить воспроизведение)

Принимает название файла. Файл нужно разместить в `/static/images/gif/`

```
+gif('Responsive')
```

Превью:

![](http://image.prntscr.com/image/4e14c539c281406c931c1ba37adf6531.png)

Воспроизведение:

![](http://image.prntscr.com/image/aa009f59ddeb4ebf868bda5125862d82.png)

## 12. Figure для изображения

```
+figure('Critical Rendering Path', conf.page, 'critical_rendering_path.png', listToRead, 5)
```
Первый аргумент - название, второй - лекция (можно использовать `conf.page`), третий и четвертый - не обязательные, нужны для ссылки на источник. 

В примере путь будет `static/images/pages/html-basics/critical_rendering_path.png`

![](http://image.prntscr.com/image/4197ba54c22b4b0bb9b00a3046b8271d.png)

## 13. Объяснение строк кода

Когда нужно объяснить, что происходит на определенной строке во фрагменте кода, можно использовать миксин:

```
+line(6)
```
Он выведет надпись "line 6 - " и выделит ее цветом:
![](http://image.prntscr.com/image/e5fe1e3bdb4e47f485c92fc1d8d28887.png)

## 14. Пробел

Иногда нужно добавить пробел в конце или начале строки, чтобы его не порезал индент или сборщик. Тогда пригодится миксин:

```
+space()
```
