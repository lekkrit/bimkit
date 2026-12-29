<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="img/cover-dark.svg"><img src="img/cover-light.svg" width="838" alt="MazzaBIM. Инструменты для проектирования в Revit"></picture>
</p>

<p align="center">
<b>MazzaBIM</b> — надстройка Revit для проектировщиков.<br>
39 функций на одной вкладке: от трассы воздуховода до листов и показа модели&nbsp;заказчику.
</p>

<p align="center">
<a href="https://github.com/lekkrit/mazzabim/releases/latest/download/MazzaBIM-Setup.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="img/download-dark.svg"><img src="img/download-light.svg" width="196" height="52" alt="Скачать MazzaBIM"></picture></a>
<a href="https://github.com/lekkrit/mazzabim/releases/latest"><picture><source media="(prefers-color-scheme: dark)" srcset="img/version-dark.svg"><img src="img/version-light.svg" width="122" height="52" alt="Версия 1.1.0, Revit 2024–2027"></picture></a>
</p>

<p align="center">
<a href="img/sizing-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/sizing-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/sizing-phone-dark.png"><source media="(min-width: 481px)" srcset="img/sizing-light.png"><source media="(max-width: 480px)" srcset="img/sizing-phone-light.png"><img src="img/sizing-light.png" width="838" alt="«Подбор сечений»: участки системы, сечение было и стало, скорость до и после"></picture></a>
</p>

## Как установить

1. Скачайте [MazzaBIM-Setup.exe](https://github.com/lekkrit/mazzabim/releases/latest/download/MazzaBIM-Setup.exe).
2. Закройте Revit и запустите файл. Windows предупредила о неизвестном издателе — нажмите «Подробнее», затем «Выполнить в любом случае»:
   цифровой подписи у программы пока нет. Найденные версии Revit уже отмечены, права администратора не нужны.
3. Откройте Revit. В окне «Надстройка без подписи» нажмите «Всегда загружать»: появится вкладка MazzaBIM.

<p align="center">
<a href="img/setup-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/setup-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/setup-phone-dark.png"><source media="(min-width: 481px)" srcset="img/setup-light.png"><source media="(max-width: 480px)" srcset="img/setup-phone-light.png"><img src="img/setup-light.png" width="640" alt="Установщик: выбор версий Revit"></picture></a>
</p>

## Что внутри

Панели стоят в том же порядке, что на ленте. Нажмите на картинку — она откроется крупно.

Ненужные группы функций выключаются в «Настройки» → «Модули»: лента изменится после перезапуска Revit.

### MazzaBIM

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/mazzabim-dark.svg"><img src="img/icons/mazzabim-light.svg" width="48" height="48" align="right" alt=""></picture>**Кнопка MazzaBIM**<br>
Показывает все команды плитками и ищет одной строкой их и всё, что есть в проекте.

### Воздуховоды

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/ductroute-dark.svg"><img src="img/icons/ductroute-light.svg" width="48" height="48" align="right" alt=""></picture>**Трасса воздуховодов**<br>
Ведёт трассу кнопками-стрелками, подключает решётки, обходит препятствия.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/ductarea-dark.svg"><img src="img/icons/ductarea-light.svg" width="48" height="48" align="right" alt=""></picture>**Площадь воздуховодов**<br>
Считает площадь и массу металла, пишет их в параметры и в Excel для завода.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/airvelocity-dark.svg"><img src="img/icons/airvelocity-light.svg" width="48" height="48" align="right" alt=""></picture>**Проверка скоростей**<br>
Находит участки, где воздух быстрее предела, и подсвечивает их на виде.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/ductsizing-dark.svg"><img src="img/icons/ductsizing-light.svg" width="48" height="48" align="right" alt=""></picture>**Подбор сечений**<br>
Подбирает сечения под предел скорости и меняет воздуховоды вместе с фитингами.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/airunit-dark.svg"><img src="img/icons/airunit-light.svg" width="48" height="48" align="right" alt=""></picture>**Конструктор вентустановок**<br>
Собирает вентустановку по листу подбора и сохраняет её семейством с соединителями.

<p align="center">
<a href="img/airunit-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/airunit-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/airunit-phone-dark.png"><source media="(min-width: 481px)" srcset="img/airunit-light.png"><source media="(max-width: 480px)" srcset="img/airunit-phone-light.png"><img src="img/airunit-light.png" width="838" alt="«Конструктор вентустановок»: секции притока и вытяжки, установка в 3D с размерами, свойства нагревателя"></picture></a>
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/plenum-dark.svg"><img src="img/icons/plenum-light.svg" width="48" height="48" align="right" alt=""></picture>**Камера статического давления**<br>
Пленум с врезками или адаптер под решётку из проекта — семейством с параметрами ADSK.

<p align="center">
<a href="img/plenum-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/plenum-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/plenum-phone-dark.png"><source media="(min-width: 481px)" srcset="img/plenum-light.png"><source media="(max-width: 480px)" srcset="img/plenum-phone-light.png"><img src="img/plenum-light.png" width="838" alt="«Камера статического давления»: короб с тремя врезками в 3D, чертёж грани, диаметры и скорости"></picture></a>
</p>

### Трубы

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/piperoute-dark.svg"><img src="img/icons/piperoute-light.svg" width="48" height="48" align="right" alt=""></picture>**Трасса труб**<br>
Ведёт кнопками-стрелками трубу с уклоном до 3 % или пару фреоновых, ставит рефнеты.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/pipespecification-dark.svg"><img src="img/icons/pipespecification-light.svg" width="48" height="48" align="right" alt=""></picture>**Спецификация по трубам**<br>
Собирает трубы, изоляцию, фитинги и арматуру в один список Excel.

### Проверка

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/netcheck-dark.svg"><img src="img/icons/netcheck-light.svg" width="48" height="48" align="right" alt=""></picture>**Проверить сети**<br>
Находит разрывы, открытые концы и решётки без расхода, часть исправляет одной кнопкой.

<p align="center">
<a href="img/netcheck-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/netcheck-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/netcheck-phone-dark.png"><source media="(min-width: 481px)" srcset="img/netcheck-light.png"><source media="(max-width: 480px)" srcset="img/netcheck-phone-light.png"><img src="img/netcheck-light.png" width="838" alt="«Проверить сети»: список ошибок сети, справа — что не так и кнопка «Соединить»"></picture></a>
</p>

### Расчёты

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/heatloss-dark.svg"><img src="img/icons/heatloss-light.svg" width="48" height="48" align="right" alt=""></picture>**Расчёт теплопотерь**<br>
Считает, сколько тепла теряет каждое помещение, ставит марки и делает ведомость.

<p align="center">
<a href="img/heatloss-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/heatloss-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/heatloss-phone-dark.png"><source media="(min-width: 481px)" srcset="img/heatloss-light.png"><source media="(max-width: 480px)" srcset="img/heatloss-phone-light.png"><img src="img/heatloss-light.png" width="838" alt="«Расчёт теплопотерь»: потери помещений, план кабинета и счёт одной стены"></picture></a>
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/calculator-dark.svg"><img src="img/icons/calculator-light.svg" width="48" height="48" align="right" alt=""></picture>**Инженерный калькулятор**<br>
Переводит единицы, считает скорость и размер воздуховода, расход теплоносителя.

### Мебель

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/furniture-dark.svg"><img src="img/icons/furniture-light.svg" width="48" height="48" align="right" alt=""></picture>**Конструктор мебели**<br>
Собирает шкаф, комод, тумбу или стеллаж и ставит в проект обычным семейством.

<p align="center">
<a href="img/furniture-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/furniture-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/furniture-phone-dark.png"><source media="(min-width: 481px)" srcset="img/furniture-light.png"><source media="(max-width: 480px)" srcset="img/furniture-phone-light.png"><img src="img/furniture-light.png" width="838" alt="«Конструктор мебели»: шкаф с размерами, рядом он же в 3D и его свойства"></picture></a>
</p>

### Оформление

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/callouts-dark.svg"><img src="img/icons/callouts-light.svg" width="48" height="48" align="right" alt=""></picture>**Выноски**<br>
Подписывает планы, разрезы и 3D-виды вашими марками, без наложений текста и линий.

<p align="center">
<a href="img/callouts-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/callouts-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/callouts-phone-dark.png"><source media="(min-width: 481px)" srcset="img/callouts-light.png"><source media="(max-width: 480px)" srcset="img/callouts-phone-light.png"><img src="img/callouts-light.png" width="838" alt="«Выноски»: план вентиляции, у каждого воздуховода и решётки — марка с линией, справа — что подписать и чем"></picture></a>
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/openings-dark.svg"><img src="img/icons/openings-light.svg" width="48" height="48" align="right" alt=""></picture>**Задание на отверстия**<br>
Ставит отверстия под трубы и воздуховоды по нормам, выдаёт листы для АР и КЖ.

### Виды и листы

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/axonometry-dark.svg"><img src="img/icons/axonometry-light.svg" width="48" height="48" align="right" alt=""></picture>**Аксонометрии**<br>
Строит схемы систем с размерами, расходами и отметками, сразу на листах.

<p align="center">
<a href="img/axonometry-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/axonometry-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/axonometry-phone-dark.png"><source media="(min-width: 481px)" srcset="img/axonometry-light.png"><source media="(max-width: 480px)" srcset="img/axonometry-phone-light.png"><img src="img/axonometry-light.png" width="838" alt="«Аксонометрии»: схема двухтрубного отопления с диаметрами и отметками"></picture></a>
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/elevations-dark.svg"><img src="img/icons/elevations-light.svg" width="48" height="48" align="right" alt=""></picture>**Развёртки**<br>
Делает развёртки стен по помещениям или выбранным стенам, с именами и на листах.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/productsketch-dark.svg"><img src="img/icons/productsketch-light.svg" width="48" height="48" align="right" alt=""></picture>**Эскиз изделия**<br>
Чертит любое изделие из модели: виды, аксонометрию и настоящие размеры — на легенде.

<p align="center">
<a href="img/sketch-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/sketch-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/sketch-phone-dark.png"><source media="(min-width: 481px)" srcset="img/sketch-light.png"><source media="(max-width: 480px)" srcset="img/sketch-phone-light.png"><img src="img/sketch-light.png" width="838" alt="«Эскиз»: кронштейн спереди, слева, сверху и в аксонометрии, с размерами"></picture></a>
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/viewaligner-dark.svg"><img src="img/icons/viewaligner-light.svg" width="48" height="48" align="right" alt=""></picture>**Выравниватель видов**<br>
Подгоняет виды под выбранный вами: обрезка, масштаб, место на листе.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/sheetnumbers-dark.svg"><img src="img/icons/sheetnumbers-light.svg" width="48" height="48" align="right" alt=""></picture>**Нумератор листов**<br>
Меняет номера листов по правилу или перетаскиванием строк.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/renamer-dark.svg"><img src="img/icons/renamer-light.svg" width="48" height="48" align="right" alt=""></picture>**Переименователь видов и листов**<br>
Меняет имена видов и листов по правилам и заранее показывает, что получится.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/sheetexport-dark.svg"><img src="img/icons/sheetexport-light.svg" width="48" height="48" align="right" alt=""></picture>**Экспорт листов**<br>
Выгружает листы в PDF, DWG, DXF и DWF с предпросмотром, модель — в IFC.

<p align="center">
<a href="img/sheetexport-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/sheetexport-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/sheetexport-phone-dark.png"><source media="(min-width: 481px)" srcset="img/sheetexport-light.png"><source media="(max-width: 480px)" srcset="img/sheetexport-phone-light.png"><img src="img/sheetexport-light.png" width="838" alt="«Экспорт листов»: листы проекта, форматы и папка"></picture></a>
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/pdfimport-dark.svg"><img src="img/icons/pdfimport-light.svg" width="48" height="48" align="right" alt=""></picture>**Импорт PDF**<br>
Ставит страницы PDF на листы и виды в настоящем размере и чётко.

<p align="center">
<a href="img/pdfimport-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/pdfimport-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/pdfimport-phone-dark.png"><source media="(min-width: 481px)" srcset="img/pdfimport-light.png"><source media="(max-width: 480px)" srcset="img/pdfimport-phone-light.png"><img src="img/pdfimport-light.png" width="838" alt="«Импорт PDF»: страницы трёх файлов, их будущие номера и выбор, куда поставить"></picture></a>
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/sectionbox-dark.svg"><img src="img/icons/sectionbox-light.svg" width="48" height="48" align="right" alt=""></picture>**3D-подрезка**<br>
Открывает 3D-вид только вокруг выбранных элементов, в том числе из связи.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/mobileexport-dark.svg"><img src="img/icons/mobileexport-light.svg" width="48" height="48" align="right" alt=""></picture>**Модель в телефон**<br>
Сохраняет виды, листы и 3D одним файлом для браузера на Android или компьютере.

<p align="center">
<a href="img/mobile-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/mobile-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/mobile-phone-dark.png"><source media="(min-width: 481px)" srcset="img/mobile-light.png"><source media="(max-width: 480px)" srcset="img/mobile-phone-light.png"><img src="img/mobile-light.png" width="838" alt="«Модель в телефон»: на компьютере дом в 3D, на телефоне план и свойства трубы"></picture></a>
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/mobilemarkupsimport-dark.svg"><img src="img/icons/mobilemarkupsimport-light.svg" width="48" height="48" align="right" alt=""></picture>**Замечания с телефона**<br>
Переносит в Revit замечания с фото и пометки, сделанные на объекте.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/viewback-dark.svg"><img src="img/icons/viewback-light.svg" width="48" height="48" align="right" alt=""></picture>**Назад, Вперёд**<br>
Возвращает на прежний вид, в то же место и масштаб, и обратно.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/recentviews-dark.svg"><img src="img/icons/recentviews-light.svg" width="48" height="48" align="right" alt=""></picture>**Последние виды**<br>
Показывает виды, на которых вы были, и возвращает виды прошлого раза.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/projectfind-dark.svg"><img src="img/icons/projectfind-light.svg" width="48" height="48" align="right" alt=""></picture>**Найти в проекте**<br>
Ищет одной строкой листы, виды, помещения, системы, марки и семейства.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/elementcard-dark.svg"><img src="img/icons/elementcard-light.svg" width="48" height="48" align="right" alt=""></picture>**Карточка у курсора**<br>
Показывает рядом с курсором главные параметры элемента, по которому вы щёлкнули.

### Визуализация

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/visualization-dark.svg"><img src="img/icons/visualization-light.svg" width="48" height="48" align="right" alt=""></picture>**Визуализация**<br>
Показывает модель в отдельном окне с облётом и прогулкой, правки видны сразу.

<p align="center">
<a href="img/visualization-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/visualization-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/visualization-phone-dark.png"><source media="(min-width: 481px)" srcset="img/visualization-light.png"><source media="(max-width: 480px)" srcset="img/visualization-phone-light.png"><img src="img/visualization-light.png" width="838" alt="«Визуализация»: дом просвечен, видны системы и куда идёт поток"></picture></a>
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/visualizationplus-dark.svg"><img src="img/icons/visualizationplus-light.svg" width="48" height="48" align="right" alt=""></picture>**Визуализация+**<br>
Даёт картинку реалистичнее: отражённый свет, на видеокартах RTX — трассировка лучей.

<p align="center">
<a href="img/visualizationplus-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/visualizationplus-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/visualizationplus-phone-dark.png"><source media="(min-width: 481px)" srcset="img/visualizationplus-light.png"><source media="(max-width: 480px)" srcset="img/visualizationplus-phone-light.png"><img src="img/visualizationplus-light.png" width="838" alt="«Визуализация+»: дом просвечен, воздуховоды раскрашены по скорости воздуха"></picture></a>
</p>

### Семейства

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/familylibrary-dark.svg"><img src="img/icons/familylibrary-light.svg" width="48" height="48" align="right" alt=""></picture>**Библиотека семейств**<br>
Показывает ваши семейства карточками: щёлкнули — и семейство у курсора.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/familyupdate-dark.svg"><img src="img/icons/familyupdate-light.svg" width="48" height="48" align="right" alt=""></picture>**Обновить семейства**<br>
Сравнивает семейства проекта с библиотекой и обновляет отмеченные.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/familyreplace-dark.svg"><img src="img/icons/familyreplace-light.svg" width="48" height="48" align="right" alt=""></picture>**Заменить семейство**<br>
Меняет одно семейство на другое по всему проекту, с размерами и параметрами.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/familyunused-dark.svg"><img src="img/icons/familyunused-light.svg" width="48" height="48" align="right" alt=""></picture>**Лишнее в проекте**<br>
Находит неиспользуемые семейства, дубли и самые тяжёлые, удаляет отмеченное.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/familysave-dark.svg"><img src="img/icons/familysave-light.svg" width="48" height="48" align="right" alt=""></picture>**Сохранить в библиотеку**<br>
Сохраняет семейство из проекта файлом в вашу папку.

«Обновить», «Заменить» и «Лишнее» — в списке под кнопкой библиотеки.

### Связи

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/linkmanager-dark.svg"><img src="img/icons/linkmanager-light.svg" width="48" height="48" align="right" alt=""></picture>**Менеджер связей**<br>
Показывает, какие связи устарели или потерялись, обновляет их и находит файлы.

### Excel

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/tabletoschedule-dark.svg"><img src="img/icons/tabletoschedule-light.svg" width="48" height="48" align="right" alt=""></picture>**Таблица в спецификацию**<br>
Ставит таблицу из Excel или Word на лист как спецификацию Revit.

### Сервис

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/settings-dark.svg"><img src="img/icons/settings-light.svg" width="48" height="48" align="right" alt=""></picture>**Настройки**<br>
Меняет тему и углы окон, включает автосохранение и напоминания.

<picture><source media="(prefers-color-scheme: dark)" srcset="img/icons/about-dark.svg"><img src="img/icons/about-light.svg" width="48" height="48" align="right" alt=""></picture>**О программе**<br>
Показывает версию и открывает папку с журналом работы: он нужен, если что-то сломалось.

## Мой диспетчер

Своя панель видов и листов внутри Revit: папки с цветом и значком, поиск, любимые семейства одним щелчком. Порядок хранится на
вашем компьютере, коллеги его не видят.

Кнопки на ленте у неё нет. Откройте «Настройки» → «Мой диспетчер», включите переключатель и нажмите «Сохранить».

## Вид окон

Тема — светлая, тёмная или как в Revit. Углы — скруглённые или прямые: на картинке скруглённые вверху, прямые под ними. Выберите в
«Настройки» → «Общие»: окна изменятся сразу. Окна «Визуализация» и «Визуализация+» всегда тёмные.

<p align="center">
<a href="img/corners-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/corners-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/corners-phone-dark.png"><source media="(min-width: 481px)" srcset="img/corners-light.png"><source media="(max-width: 480px)" srcset="img/corners-phone-light.png"><img src="img/corners-light.png" width="838" alt="Одно и то же окно в светлой и тёмной теме, со скруглёнными и прямыми углами"></picture></a>
</p>

С 1 декабря по 24 января окна и вкладка MazzaBIM на ленте — в новогоднем наряде: гирлянда и снег. На чертежах, листах и в выгруженных
файлах праздника нет. Не нравится — выключите: «Настройки» → «Общие» → «Новогодний вид».

<p align="center">
<a href="img/newyear-light.png?raw=true"><picture><source media="(prefers-color-scheme: dark) and (min-width: 481px)" srcset="img/newyear-dark.png"><source media="(prefers-color-scheme: dark)" srcset="img/newyear-phone-dark.png"><source media="(min-width: 481px)" srcset="img/newyear-light.png"><source media="(max-width: 480px)" srcset="img/newyear-phone-light.png"><img src="img/newyear-light.png" width="838" alt="Шапка окна в новогоднем наряде: гирлянда и снег на знаке, светлая и тёмная тема"></picture></a>
</p>

## Обновления

Значок MazzaBIM у часов сам находит новую версию, проверяет, что файл не подменили, и ставит её, когда Revit закрыт.
Новая версия не понравилась — щёлкните по значку правой кнопкой и выберите «История версий»: прошлую можно вернуть.

Что изменилось, написано на [странице выпусков](https://github.com/lekkrit/mazzabim/releases).

## Что нужно

- Revit 2024, 2025, 2026 или 2027.
- Windows 10 или 11.
- Для «Визуализации+» — видеокарта с DirectX 12, лучше дискретная. Трассировка лучей — на видеокартах с её поддержкой (RTX).
- Для «Модели в телефон» — браузер на Android или на компьютере.

## Как удалить

«Параметры» Windows → «Приложения» → «Установленные приложения» → MazzaBIM → «Удалить». В Windows 10 список открывается сразу.
Проекты Revit не изменятся, ваши настройки останутся на компьютере.

## Ошибка или идея

[Создайте обращение](https://github.com/lekkrit/mazzabim/issues/new/choose): форма подскажет, что указать.
