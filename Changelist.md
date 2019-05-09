### Changelist

Russian and English translation (see below) // Русская и английская версия перевода(смотрите ниже)

## v0.7
[EN]
- The bottom panel is back, you can turn it off in the settings
- Now if the editor is included "everywhere", then it will work in the loaded saves too
- A full patch for Realistic planets: now the choice of a template and the status of the editor can be selected directly in the setup
of the world.
Known problem: if you select a planet type other than the standard one, the “Immediate update” does not work.
I don `t know why, the problem is somewhere in the Realistic planets tile settings.
- Full integration with Edb prepare carefull
- Editor of generated rocks and caves in tiles;
- Updated editor of the parameters of tiles;

[RU]
- Нижняя панель вернута, её можно отключить в настройках
- Теперь если включен редактор "везде", то он будет работать и в загруженных сохранениях тоже
- Полноценный патч для Realistic planets: теперь выбор шаблона и статус редактора можно выбрать непосредственно при настроке
мира. 
Известная проблема: если выбрать тип планеты кроме стандартного, то "Немедленное обновление" не работает. 
Я незнаю почему, проблема где-то в настройках тайлов Realistic planets.
- Полная интеграция с Edb prepare carefull
- Редактор генерируемых пород и пещер у тайлов;
- Обновленный редактор параметров тайлов;

## v0.6
[RU]
- Добавлены настройки мода: можно включить постоянный режим для редактора(временный патч для relastic planets и других подобных модов), 
установить hotkeys для меню;
- Добавлены кнопки "Удалить все реки" и "Удалить все дороги"; @suggestion by @Temenat
- Добавлен вывод ID тайла в меню, где это необходимо;
- Редактор глобальных объектов:
	* Заброшенные и уничтоженные поселения
	* Скрытый корабль
	* Настраиваемый одиночный объект(оутпост, засады и т.д)
	* Схрон
	* Месторождение
	* Беженец
	* Лагерь заключенных
- Добавлены кнопки "Установить горы на всю карту" и "Установить горы на все тайлы выбранного биома" @suggestion by @Temenat
- Уведомления о совершенных действиях
- Редактирование надписей @suggestion by @Nachalas
- Важные изменения в системе шаблонов!!!: теперь шаблоны находятся в папке с сохранениями, в папке WorldTemplates.
Формат: внутри папка <WorldTemplatesName>, в ней 2 файла:
	- информация о шаблоне info.xml
	- шаблон <file>.rws
- Режим рисования для дорог и рек

[EN]
 Added mod settings: you can enable the permanent mode for the editor (temporary patch for relastic planets and other similar mods),
set hotkeys for the menu;
- Added buttons "Delete all rivers" and "Delete all roads"; @suggestion by @Temenat
- Added display of tile ID in the menu where it is needed;
- Editor of world objects:
	* Abandoned and unit settlements
	* Hidden ship
	* Customizable single object (outpost, ambush, etc.)
	* item stash
	* Resource field
	* Refugee
	* Prison camp
- Added buttons "Set mountains to the whole map" and "Set mountains on all tiles of the selected biome" @suggestion by @Temenat
- Action Notifications
- Global labels editor @suggestion by @Nachalas
- Important changes in the template system !!!: now the templates are located in the save folder, in the WorldTemplates folder.
Format: inside the folder <WorldTemplatesName>, there are 2 files in it:
- info.xml template information
- template <file> .rws
- Drawing mode for roads and rivers

## v0.5
- Добавлен редактор товаров поселения:<br>
Вы можете выбрать категорию, материал изготовления, качество, а так-же количество товара на продажу.

## v0.4
- Реструктуризация кода;
- Добавлена кнопка "Удалить все поселения";
- Добавлена кнопка "Удалить все надписи";
- Редактор готовых шаблонов (требуется поставить галочку Редактор и выбрать шаблон);