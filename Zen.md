## Важно соблюдать базовые правила программирования и стандарты кодирования

Почему? Да потому что так ваш код будет красивее, а зачастую и эффективнее.  

**Буду рад, если вы тоже присоединитесь к расширению данного справочника.**

А еще сейчас, зачастую, применяются методы авто-форматирования, которые сильно облегчают жизнь, особенно в таких языках, как Go ([gofmt][gofmt]) и Python ([autopep8][autopep8]).

[gofmt]: https://golang.org/cmd/gofmt/
[autopep8]: https://pypi.python.org/pypi/autopep8/

## С/С++

[90 рекомендаций по стилю написания][90-rec-cpp] - перевод [вот этого][geosoft-guide] прекрасного style-guide-а

[C++ Core Guidelines][cpp-core-guidelines] - что это такое и зачем, можете прочитать на [Хабре][habr-core-guideline]  

[10 важных правил NASA][habr-ten-rules] - перевод [оригинальной статьи][ten-rules] на Хабре

[Google C++ style guide][google-cpp-style] - понятно из названия, но Google не всегда значит "круто"

[Linux Kernel coding style][linux-style] - описание стандартов, принятых при разработке Linux-ядра

[HIC++][hicpp] - весьма популярный и очень полный стандарт

[MISRA C/C++][misra] - ссылка на вики еще одного довольно популярного и большого стандарта

[cpp-core-guidelines]: https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md#S-philosophy
[habr-core-guideline]: https://habrahabr.ru/post/267413/
[habr-ten-rules]: https://habrahabr.ru/company/hexlet/blog/303160/
[ten-rules]: http://web.eecs.umich.edu/~imarkov/10rules.pdf
[90-rec-cpp]: https://habrahabr.ru/post/172091/
[geosoft-guide]: http://geosoft.no/development/cppstyle.html
[google-cpp-style]: https://google.github.io/styleguide/cppguide.html
[linux-style]: https://01.org/linuxgraphics/gfx-docs/drm/process/coding-style.html
[misra]: https://en.wikipedia.org/wiki/MISRA_C
[hicpp]: http://www.codingstandard.com/section/index/

## Python

[Pep 8][pep-8] - перевод [оригинального][origin-pep-8] style-guide.

[Zen of Python](https://www.python.org/dev/peps/pep-0020/#the-zen-of-python) - Перевод с [wiki](https://ru.wikipedia.org/wiki/Python#%D0%A4%D0%B8%D0%BB%D0%BE%D1%81%D0%BE%D1%84%D0%B8%D1%8F):  

     1	Красивое лучше, чем уродливое.
     2	Явное лучше, чем неявное.
     3	Простое лучше, чем сложное.
     4	Сложное лучше, чем запутанное.
     5	Плоское лучше, чем вложенное.
     6	Разреженное лучше, чем плотное.
     7	Читаемость имеет значение.
     8	Особые случаи не настолько особые, чтобы нарушать правила.
     9	При этом практичность важнее безупречности.
    10	Ошибки никогда не должны замалчиваться.
    11	Если не замалчиваются явно.
    12	Встретив двусмысленность, отбрось искушение угадать.
    13	Должен существовать один — и, желательно, только один — очевидный способ сделать это.
    14	Хотя он поначалу может быть и не очевиден, если вы не голландец.
    15	Сейчас лучше, чем никогда.
    16	Хотя никогда зачастую лучше, чем прямо сейчас.
    17	Если реализацию сложно объяснить — идея плоха.
    18	Если реализацию легко объяснить — идея, возможно, хороша.
    19	Пространства имён — отличная штука! Будем делать их побольше!

[pep-8]: https://pythonworld.ru/osnovy/pep-8-rukovodstvo-po-napisaniyu-koda-na-python.html
[origin-pep-8]: https://www.python.org/dev/peps/pep-0008/