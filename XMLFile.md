# Файл настроек
Структура документа
---

Все настройки модели хранятся одном файле в формате XML.
#
~~~~~~
<?xml version="1.0" encoding="iso-8859-1"?>
<resources>
    <section name="Globals">...</section>
    <section name="Energy">...</section>
    <section name="Elements">...</section>
</resources>
~~~~~~

Глобальные настройки
---
В секции Globals задаётся размер мира путём указания ширины в точках и отношения для высоты.

~~~~~~
<section name="Globals">
    <!-- Ширина мира и пропорция для высоты, максимум 30 000. -->
    <!-- Для проекции Меркатора 24:11 или 0.4583 -->
    <item name="EarthSize" width="1000" heightRatio="0.4583" />
</section>
~~~~~~
Размер ограничен доступной памятью компутера - при старте программы сразу выделяется память под матрицу требуемого размера. На каждую точку мира приходится две ячейки под значение солнечной и геотермальной энергии и ячейки для каждого объявленного вещества. Тип ячеек float, что для компилятора Microsoft C++ означает следующее:
- занимаемая память 4 байта (может быть больше в зависимости от оптимизации);
- диапазон значений 3.4E +/- 38 (7 digits).


Геотермальная энергия
---
В секции Energy указываются точки расположения источников геотермальной энергии. Радиус источника фиксирован - 12 точек.

~~~~~~
<section name="Energy">
    <Geothermal name="Point0">
	<point x="300" y="30"/>
    </Geothermal>
    <Geothermal name="Point1">
	<point x="500" y="21"/>
    </Geothermal>
    <Geothermal name="Point2">
	<point x="700" y="39"/>
    </Geothermal>
</section>
~~~~~~
Количество и расположение геотермальных источников не ограничено. Их название нигде не используется.

Вещества
---
В секции Elements объявляются вещества (элементы), которые существуют в модели. Также сразу может быть задано их начальное распределение.

~~~~~~
<section name="Elements">

	<!-- Вода - основа всего, и в качестве основы её летучесть меньше чем у твёрдых веществ -->
        <Element name="Water" color="cornflowerblue" volatility="0.01">
		<rect left="0" top="0" right="max" bottom="max" amount="100000"/>
	</Element>

	<!-- Газы -->
        <Element name="Oxygen" color="green" volatility="0.12">
		<rect left="0" top="0" right="0" bottom="0" amount="0"/>
	</Element>
	<Element name="CarbonDioxide" color="yellow" volatility="0.12">
		<rect left="0" top="0" right="max" bottom="max" amount="22"/>
	</Element>
	<Element name="Hydrogen" color="darkgreen" volatility="0.12">
		<rect left="0" top="0" right="max" bottom="max" amount="16"/>
	</Element>
	<Element name="Methane" color="darkviolet" volatility="0.12">
		<rect left="0" top="0" right="0" bottom="0" amount="0"/>
	</Element>
	<Element name="Hydrogen sulfide" color="aliceblue" volatility="0.12">
		<rect left="0" top="0" right="0" bottom="0" amount="0"/>
	</Element>

	<!-- Твёрдые вещества -->
	<Element name="Sulphur" color="lightyellow" volatility="0.03">
		<rect left="0" top="0" right="max" bottom="max" amount="32"/>
	</Element>
</section>
~~~~~~
Для каждого вещества указывается его название, цвет для отображения, летучесть, а также начальное распределение. Распределение указывается прямоугольником в координатах мира. Допускается использовать токен "max", вместо которого подставляется соответствующая максимальная координата мира.
Более подробно о веществах можно изучить в [Неживой мир].
Для указания цвета можно использовать его символическое имя - перечень доступных цветов приведён в [Цвета]. Принято, что выбранный цвет для элемента отмечается в комментариях в конце файла как использованный.
Количество может быть дробным. Количество прямоугольных областей для одного вещества не ограничено - при их пересечении количество вещества в точке будет увеличиваться.