# Редактирование параметров
Команда позволяет, создавать, изменять и переименовывать параметры семейства.\
При нажатии на кнопку появится диалоговое окно:\
<img width="730" height="740" alt="Диалоговое окно редактирования параметров" src="https://github.com/user-attachments/assets/b2fb36c1-28f0-40ed-b28c-7290b32ec00e" />\
В основном поле ввода можно вводить формулы по предложенному синтаксису, примеры которого отображаются при первом открытии данного окна.\
При нажатии на OK команда выполнится для текущего открытого семейства.\
Если поставить галочку "Для всех открытых семейств", команда выполнится для всех открытых семейств.
## Синтаксис
### Для создания нового параметра семейства
<table>
  <thead>
    <tr>
      <th scope="col">Синтаксис:</th>
      <th scope="col">Имя параметра</th>
      <th scope="col">Тип параметра</th>
      <th scope="col">Экземпляр/Тип</th>
      <th scope="col">Группа параметров</th>
      <th scope="col">Значение параметра</th>
      <th scope="col">==</th>
      <th scope="col">Формула</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Обязательное поле:</td>
      <td>Да</td>
      <td>Да</td>
      <td>Да</td>
      <td>Да</td>
      <td>Нет</td>
      <td>Да, если задано следующее поле</td>
      <td>Да, если нужно задать формулу</td>
    </tr>
    <tr>
      <td colspan="8"><em>Пример создания параметра типа с типом данных "текст" в группе параметров "Строительство" с заданием значения параметра и формулы</em></td>
    </tr>
    <tr>
      <td>Пример значений полей:</td>
      <td>NewParameter</td>
      <td>Text</td>
      <td>t</td>
      <td>PG_CONSTRUCTION</td>
      <td>абв</td>
      <td>==</td>
      <td>"абв"</td>
    </tr>
    <tr>
      <td>Пример записи:</td>
      <td colspan="7">

```
NewParameterName;Text;i;PG_CONSTRUCTION;абв == "абв"
```
</td>
    </tr>
    <tr>
      <td colspan="8"><em>Пример создания параметра экземпляра с типом данных "целое" в группе параметров "Свойства модели" без задания значения параметра и формулы</em></td>
    </tr>
    <tr>
      <td>Пример значений полей:</td>
      <td>NewParameter</td>
      <td>Integer</td>
      <td>i</td>
      <td>PG_ADSK_MODEL_PROPERTIES</td>
      <td></td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Пример записи:</td>
      <td colspan="7">
      
```
NewParameter;Integer;i;PG_ADSK_MODEL_PROPERTIES
```
</td>
    </tr>
    <tr>
      <td colspan="8"><em>Пример создания параметра экземпляра с типом данных "типоразмер из семейства" категории Антураж в группе параметров "Прочее" с заданием значения параметра</em></td>
    </tr>
    <tr>
      <td>Пример значений полей:</td>
      <td>NewParameter</td>
      <td>FamilyType(OST_Entourage)</td>
      <td>t</td>
      <td>PG_IVALID</td>
      <td>FamilyName : FamilyType</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Пример записи:</td>
      <td colspan="7">
      
```
NewParameter;FamilyType(OST_Entourage);t;PG_IVALID;FamilyName:FamilyType
```
</td>
    </tr>
  </tbody>
</table>

### Для задания формулы существующему параметру:
<table>
  <thead>
    <tr>
      <th scope="col">Синтаксис:</th>
      <th scope="col">Имя параметра</th>
      <th scope="col">==</th>
      <th scope="col">Формула</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Обязательное поле:</td>
      <td>Да</td>
      <td>Да</td>
      <td>Да</td>
    </tr>
    <tr>
      <td colspan="4"><em>Пример изменения формулы</em></td>
    </tr>
    <tr>
      <td>Пример значений полей:</td>
      <td>NewParameter</td>
      <td>==</td>
      <td>1 + 2</td>
    </tr>
    <tr>
      <td>Пример записи:</td>
      <td colspan="3">
      
```
NewParameter == 1 + 2
```
</td>
    </tr>
  </tbody>
</table>

### Для переименования существующего параметра (и, возможно, задания формулы)
<table>
  <thead>
    <tr>
      <th scope="col">Синтаксис:</th>
      <th scope="col">Имя параметра</th>
      <th scope="col">&gt;</th>
      <th scope="col">Новое имя параметра</th>
      <th scope="col">==</th>
      <th scope="col">Формула</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Обязательное поле:</td>
      <td>Да</td>
      <td>Да</td>
      <td>Да</td>
      <td>Да, если задано следующее поле</td>
      <td>Да, если нужно задать формулу</td>
    </tr>
    <tr>
      <td colspan="6"><em>Пример переименования параметра</em></td>
    </tr>
    <tr>
      <td>Пример значений полей:</td>
      <td>OldParameterName</td>
      <td>&gt;</td>
      <td>NewParameterName</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Пример записи:</td>
      <td colspan="5">
      
```
OldParameterName > NewParameterName
```
</td>
    </tr>
    <tr>
      <td colspan="6"><em>Пример переименования параметра с заданием формулы</em></td>
    </tr>
    <tr>
      <td>Пример значений полей:</td>
      <td>OldParameterName</td>
      <td>&gt;</td>
      <td>NewParameterName</td>
      <td>==</td>
      <td>1 + 2</td>
    </tr>
    <tr>
      <td>Пример записи:</td>
      <td colspan="5">
      
```
OldParameterName > NewParameterName == 1 + 2
```
</td>
    </tr>
  </tbody>
</table>

### Для создания общего параметра
<table>
  <thead>
    <tr>
      <th scope="col">Синтаксис:</th>
      <th scope="col">Имя общего параметра[путь к файлу общих параметров]</th>
      <th scope="col">Экземпляр/Тип</th>
      <th scope="col">Группа параметров</th>
      <th scope="col">Значение параметра</th>
      <th scope="col">==</th>
      <th scope="col">Формула</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Обязательное поле:</td>
      <td>Да</td>
      <td>Да</td>
      <td>Да</td>
      <td>Нет</td>
      <td>Да, если задано следующее поле</td>
      <td>Да, если нужно задать формулу</td>
    </tr>
    <tr>
      <td colspan="7">Пример создания общего параметра экземпляра в группе параметров "Свойства модели" с заданием значения параметра и формулы</td>
    </tr>
    <tr>
      <td>Пример значений полей:</td>
      <td>NewSharedParameter[c:\SPfs\SPF.txt]</td>
      <td>i</td>
      <td>PG_ADSK_MODEL_PROPERTIES</td>
      <td>3</td>
      <td>==</td>
      <td>1 + 2</td>
    </tr>
    <tr>
      <td>Пример записи:</td>
      <td colspan="6">
      
```
NewSharedParameter[c:\SPfs\SPF.txt];i;PG_ADSK_MODEL_PROPERTIES;3 == 1 + 2
```
</td>
    </tr>
  </tbody>
</table>

## Возможные значения поля "Тип параметра"
Возможные значения можно посмотреть в [документации Revit API](https://www.revitapidocs.com/2019/f38d847e-207f-b59a-3bd6-ebea80d5be63.htm).
<details>
<summary>Типы параметров</summary>
<table>
  <thead>
    <tr>
      <th scope="col">Тип параметра</th>
      <th scope="col">Расшифровка</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>
    
```
Text
```
</td><td>Текст</td></tr>
    <tr><td>

```
Integer
```
</td><td>Целое</td></tr>
    <tr><td>

```
Number
```
</td><td>число</td></tr>
    <tr><td>

```
Length
```
</td><td>Длина</td></tr>
    <tr><td>

```
Area
```
</td><td>Площадь</td></tr>
    <tr><td>

```
Volume
```
</td><td>Объем</td></tr>
    <tr><td>

```
Angle
```
</td><td>Угол</td></tr>
    <tr><td>

```
URL
```
</td><td>URL</td></tr>
    <tr><td>

```
Material
```
</td><td>Материал</td></tr>
    <tr><td>

```
YesNo
```
</td><td>Да/Нет</td></tr>
    <tr><td>

```
Force
```
</td><td>Усилие</td></tr>
    <tr><td>

```
LinearForce
```
</td><td>Распределенная нагрузка по линии</td></tr>
    <tr><td>

```
AreaForce
```
</td><td>Распределенная нагрузка</td></tr>
    <tr><td>

```
Moment
```
</td><td>Момент</td></tr>
    <tr><td>

```
NumberOfPoles
```
</td><td>Количество полюсов</td></tr>
    <tr><td>

```
FixtureUnit
```
</td><td>Расход приборов</td></tr>
    <tr><td>

```
LoadClassification
```
</td><td>Классификация нагрузок</td></tr>
    <tr><td>

```
Image
```
</td><td>Изображение</td></tr>
    <tr><td>

```
MultilineText
```
</td><td>Многострочный текст</td></tr>
    <tr><td>

```
HVACDensity
```
</td><td>Плотность</td></tr>
    <tr><td>

```
HVACEnergy
```
</td><td>Энергия</td></tr>
    <tr><td>

```
HVACFriction
```
</td><td>Трение</td></tr>
    <tr><td>

```
HVACPower
```
</td><td>Мощность</td></tr>
    <tr><td>

```
HVACPowerDensity
```
</td><td>Удельная мощность</td></tr>
    <tr><td>

```
HVACPressure
```
</td><td>Давление</td></tr>
    <tr><td>

```
HVACTemperature
```
</td><td>Температура</td></tr>
    <tr><td>

```
HVACVelocity
```
</td><td>Скорость</td></tr>
    <tr><td>

```
HVACAirflow
```
</td><td>Воздушный поток</td></tr>
    <tr><td>

```
HVACDuctSize
```
</td><td>Размер воздуховода</td></tr>
    <tr><td>

```
HVACCrossSection
```
</td><td>Поперечное сечение</td></tr>
    <tr><td>

```
HVACHeatGain
```
</td><td>Теплоприток</td></tr>
    <tr><td>

```
ElectricalCurrent
```
</td><td>Ток</td></tr>
    <tr><td>

```
ElectricalPotential
```
</td><td>Электрический потенциал</td></tr>
    <tr><td>

```
ElectricalFrequency
```
</td><td>Частота</td></tr>
    <tr><td>

```
ElectricalIlluminance
```
</td><td>Освещенность</td></tr>
    <tr><td>

```
ElectricalLuminousFlux
```
</td><td>Световой поток</td></tr>
    <tr><td>

```
ElectricalPower
```
</td><td>Мощность</td></tr>
    <tr><td>

```
HVACRoughness
```
</td><td>Шероховатость</td></tr>
    <tr><td>

```
ElectricalApparentPower
```
</td><td>Полная установленная мощность</td></tr>
    <tr><td>

```
ElectricalPowerDensity
```
</td><td>Удельная мощность</td></tr>
    <tr><td>

```
PipingDensity
```
</td><td>Плотность</td></tr>
    <tr><td>

```
PipingFlow
```
</td><td>Расход</td></tr>
    <tr><td>

```
PipingFriction
```
</td><td>Трение</td></tr>
    <tr><td>

```
PipingPressure
```
</td><td>Давление</td></tr>
    <tr><td>

```
PipingTemperature
```
</td><td>Температура</td></tr>
    <tr><td>

```
PipingVelocity
```
</td><td>Скорость</td></tr>
    <tr><td>

```
PipingViscosity
```
</td><td>Динамическая вязкость</td></tr>
    <tr><td>

```
PipeSize
```
</td><td>Размер трубы</td></tr>
    <tr><td>

```
PipingRoughness
```
</td><td>Шероховатость</td></tr>
    <tr><td>

```
Stress
```
</td><td>Напряжение</td></tr>
    <tr><td>

```
UnitWeight
```
</td><td>Удельный вес</td></tr>
    <tr><td>

```
ThermalExpansion
```
</td><td>Коэффициент теплового расширения</td></tr>
    <tr><td>

```
LinearMoment
```
</td><td>Линейный момент</td></tr>
    <tr><td>

```
ForcePerLength
```
</td><td>Сосредоточенный коэффициент упругости</td></tr>
    <tr><td>

```
ForceLengthPerAngle
```
</td><td>Сосредоточенный угловой коэффициент упругости</td></tr>
    <tr><td>

```
LinearForcePerLength
```
</td><td>Линейный коэффициент упругости</td></tr>
    <tr><td>

```
LinearForceLengthPerAngle
```
</td><td>Линейный угловой коэффициент упругости</td></tr>
    <tr><td>

```
AreaForcePerLength
```
</td><td>Коэффициент упругости среды</td></tr>
    <tr><td>

```
PipingVolume
```
</td><td>Объем</td></tr>
    <tr><td>

```
HVACViscosity
```
</td><td>Динамическая вязкость</td></tr>
    <tr><td>

```
HVACCoefficientOfHeatTransfer
```
</td><td>Коэффициент теплопередачи</td></tr>
    <tr><td>

```
HVACAirflowDensity
```
</td><td>Плотность воздушного потока</td></tr>
    <tr><td>

```
Slope
```
</td><td>Уклон</td></tr>
    <tr><td>

```
HVACCoolingLoad
```
</td><td>Холодильная нагрузка</td></tr>
    <tr><td>

```
HVACCoolingLoadDividedByArea
```
</td><td>Холодильная нагрузка на единицу площади</td></tr>
    <tr><td>

```
HVACCoolingLoadDividedByVolume
```
</td><td>Холодильная нагрузка, разделенная на объем</td></tr>
    <tr><td>

```
HVACHeatingLoad
```
</td><td>Отопительная нагрузка</td></tr>
    <tr><td>

```
HVACHeatingLoadDividedByArea
```
</td><td>Отопительная нагрузка на единицу площади</td></tr>
    <tr><td>

```
HVACHeatingLoadDividedByVolume
```
</td><td>Отопительная нагрузка, разделенная на объем</td></tr>
    <tr><td>

```
HVACAirflowDividedByVolume
```
</td><td>Воздушный поток, разделенный на объем</td></tr>
    <tr><td>

```
HVACAirflowDividedByCoolingLoad
```
</td><td>Воздушный поток, разделенный на холодильную нагрузку</td></tr>
    <tr><td>

```
HVACAreaDividedByCoolingLoad
```
</td><td>Площадь, отнесенная к холодильной нагрузке</td></tr>
    <tr><td>

```
WireSize
```
</td><td>Диаметр провода</td></tr>
    <tr><td>

```
HVACSlope
```
</td><td>Уклон</td></tr>
    <tr><td>

```
PipingSlope
```
</td><td>Уклон</td></tr>
    <tr><td>

```
Currency
```
</td><td>Денежная единица</td></tr>
    <tr><td>

```
ElectricalEfficacy
```
</td><td>Эффективность</td></tr>
    <tr><td>

```
ElectricalWattage
```
</td><td>Мощность</td></tr>
    <tr><td>

```
ColorTemperature
```
</td><td>Цветовая температура</td></tr>
    <tr><td>

```
ElectricalLuminousIntensity
```
</td><td>Сила света</td></tr>
    <tr><td>

```
ElectricalLuminance
```
</td><td>Яркость</td></tr>
    <tr><td>

```
HVACAreaDividedByHeatingLoad
```
</td><td>Площадь на единицу отопительной нагрузки</td></tr>
    <tr><td>

```
HVACFactor
```
</td><td>Коэффициент</td></tr>
    <tr><td>

```
ElectricalTemperature
```
</td><td>Температура</td></tr>
    <tr><td>

```
ElectricalCableTraySize
```
</td><td>Размер кабельного лотка</td></tr>
    <tr><td>

```
ElectricalConduitSize
```
</td><td>Размер короба</td></tr>
    <tr><td>

```
ReinforcementVolume
```
</td><td>Объем арматуры</td></tr>
    <tr><td>

```
ReinforcementLength
```
</td><td>Длина армирования</td></tr>
    <tr><td>

```
ElectricalDemandFactor
```
</td><td>Коэффициент спроса нагрузки</td></tr>
    <tr><td>

```
HVACDuctInsulationThickness
```
</td><td>Толщина изоляции воздуховода</td></tr>
    <tr><td>

```
HVACDuctLiningThickness
```
</td><td>Толщина внутренней изоляции воздуховода</td></tr>
    <tr><td>

```
PipeInsulationThickness
```
</td><td>Толщина изоляции трубы</td></tr>
    <tr><td>

```
HVACThermalResistance
```
</td><td>Термостойкость</td></tr>
    <tr><td>

```
HVACThermalMass
```
</td><td>Тепловая нагрузка</td></tr>
    <tr><td>

```
Acceleration
```
</td><td>Ускорение</td></tr>
    <tr><td>

```
BarDiameter
```
</td><td>Диаметр стержня</td></tr>
    <tr><td>

```
CrackWidth
```
</td><td>Ширина трещины</td></tr>
    <tr><td>

```
DisplacementDeflection
```
</td><td>Смещение/прогиб</td></tr>
    <tr><td>

```
Energy
```
</td><td>Энергия</td></tr>
    <tr><td>

```
StructuralFrequency
```
</td><td>Частота</td></tr>
    <tr><td>

```
Mass
```
</td><td>Масса</td></tr>
    <tr><td>

```
MassPerUnitLength
```
</td><td>Масса на единицу длины</td></tr>
    <tr><td>

```
MomentOfInertia
```
</td><td>Момент инерции</td></tr>
    <tr><td>

```
SurfaceArea
```
</td><td>Площадь поверхности на единицу длины</td></tr>
    <tr><td>

```
Period
```
</td><td>Период</td></tr>
    <tr><td>

```
Pulsation
```
</td><td>Пульсация</td></tr>
    <tr><td>

```
ReinforcementArea
```
</td><td>Площадь армирования</td></tr>
    <tr><td>

```
ReinforcementAreaPerUnitLength
```
</td><td>Армирование по площади на единицу длины</td></tr>
    <tr><td>

```
ReinforcementCover
```
</td><td>Защитный слой армирования</td></tr>
    <tr><td>

```
ReinforcementSpacing
```
</td><td>Интервал армирования</td></tr>
    <tr><td>

```
Rotation
```
</td><td>Поворот</td></tr>
    <tr><td>

```
SectionArea
```
</td><td>Площадь сечения</td></tr>
    <tr><td>

```
SectionDimension
```
</td><td>Размеры сечения</td></tr>
    <tr><td>

```
SectionModulus
```
</td><td>Момент сопротивления сечения</td></tr>
    <tr><td>

```
SectionProperty
```
</td><td>Свойство сечения</td></tr>
    <tr><td>

```
StructuralVelocity
```
</td><td>Скорость</td></tr>
    <tr><td>

```
WarpingConstant
```
</td><td>Постоянная перекоса</td></tr>
    <tr><td>

```
Weight
```
</td><td>Вес</td></tr>
    <tr><td>

```
WeightPerUnitLength
```
</td><td>Вес на единицу длины</td></tr>
    <tr><td>

```
HVACThermalConductivity
```
</td><td>Теплопроводность</td></tr>
    <tr><td>

```
HVACSpecificHeat
```
</td><td>Удельная теплоемкость</td></tr>
    <tr><td>

```
HVACSpecificHeatOfVaporization
```
</td><td>Удельная теплоемкость парообразования</td></tr>
    <tr><td>

```
HVACPermeability
```
</td><td>Проницаемость</td></tr>
    <tr><td>

```
ElectricalResistivity
```
</td><td>Электрическое удельное сопротивление</td></tr>
    <tr><td>

```
MassDensity
```
</td><td>Массовая плотность</td></tr>
    <tr><td>

```
MassPerUnitArea
```
</td><td>Масса на единицу площади</td></tr>
    <tr><td>

```
PipeDimension
```
</td><td>Размер трубы</td></tr>
    <tr><td>

```
PipeMass
```
</td><td>Масса</td></tr>
    <tr><td>

```
PipeMassPerUnitLength
```
</td><td>Масса на единицу длины</td></tr>
    <tr><td>

```
HVACTemperatureDifference
```
</td><td>Перепад температур</td></tr>
    <tr><td>

```
PipingTemperatureDifference
```
</td><td>Перепад температур</td></tr>
    <tr><td>

```
ElectricalTemperatureDifference
```
</td><td>Перепад температур</td></tr>
    <tr><td>

```
TimeInterval
```
</td><td>Время</td></tr>
    <tr><td>

```
Speed
```
</td><td>Скорость</td></tr>
    <tr><td>

```
Stationing
```
</td><td>Пикетаж</td></tr>
  </tbody>
</table>
</details>

## Возможные значения поля "Группа параметров"
Возможные значения можно посмотреть в [документации Revit API](https://www.revitapidocs.com/2019/9942b791-2892-0658-303e-abf99675c5a6.htm).
<details>
<summary>Группы параметров</summary>
<table>
  <thead>
    <tr>
      <th scope="col">Группа параметров</th>
      <th scope="col">Расшифровка</th>
    </tr>
  </thead>
  <tbody>
<tr><td>

```
PG_ROUTE_ANALYSIS
```
</td><td>Анализ трассировки</td></tr>
<tr><td>

```
PG_GEO_LOCATION
```
</td><td>Геопозиционирование</td></tr>
<tr><td>

```
PG_STRUCTURAL_SECTION_GEOMETRY
```
</td><td>Геометрия сечения несущей конструкции</td></tr>
<tr><td>

```
PG_ENERGY_ANALYSIS_BLDG_CONS_MTL_THERMAL_PROPS
```
</td><td>Тепловые свойства материала</td></tr>
<tr><td>

```
PG_ENERGY_ANALYSIS_ROOM_SPACE_DATA
```
</td><td>Данные о помещении/пространстве</td></tr>
<tr><td>

```
PG_ENERGY_ANALYSIS_BUILDING_DATA
```
</td><td>Данные о здании</td></tr>
<tr><td>

```
PG_COUPLER_ARRAY
```
</td><td>Набор</td></tr>
<tr><td>

```
PG_ENERGY_ANALYSIS_ADVANCED
```
</td><td>Расширенная</td></tr>
<tr><td>

```
PG_RELEASES_MEMBER_FORCES
```
</td><td>Снятие связей/усилия для элемента</td></tr>
<tr><td>

```
PG_SECONDARY_END
```
</td><td>Второстепенный конец</td></tr>
<tr><td>

```
PG_PRIMARY_END
```
</td><td>Основной конец</td></tr>
<tr><td>

```
PG_MOMENTS
```
</td><td>Моменты</td></tr>
<tr><td>

```
PG_FORCES
```
</td><td>Силы</td></tr>
<tr><td>

```
PG_FABRICATION_PRODUCT_DATA
```
</td><td>Данные о продукте производителя</td></tr>
<tr><td>

```
PG_REFERENCE
```
</td><td>Ссылка</td></tr>
<tr><td>

```
PG_GEOMETRY_POSITIONING
```
</td><td>Геометрическое положение</td></tr>
<tr><td>

```
PG_DIVISION_GEOMETRY
```
</td><td>Геометрия разделения</td></tr>
<tr><td>

```
PG_SEGMENTS_FITTINGS
```
</td><td>Сегменты и соединительные детали</td></tr>
<tr><td>

```
PG_CONTINUOUSRAIL_END_TOP_EXTENSION
```
</td><td>Примыкание (конец/верх)</td></tr>
<tr><td>

```
PG_CONTINUOUSRAIL_BEGIN_BOTTOM_EXTENSION
```
</td><td>Примыкание (начало/низ)</td></tr>
<tr><td>

```
PG_STAIRS_WINDERS
```
</td><td>Забежные ступени</td></tr>
<tr><td>

```
PG_STAIRS_SUPPORTS
```
</td><td>Опоры</td></tr>
<tr><td>

```
PG_STAIRS_OPEN_END_CONNECTION
```
</td><td>Соединение в конце</td></tr>
<tr><td>

```
PG_RAILING_SYSTEM_SECONDARY_FAMILY_HANDRAILS
```
</td><td>Перила 2</td></tr>
<tr><td>

```
PG_TERMINTATION
```
</td><td>Ограничения</td></tr>
<tr><td>

```
PG_STAIRS_TREADS_RISERS
```
</td><td>Проступи/подступенки</td></tr>
<tr><td>

```
PG_STAIRS_CALCULATOR_RULES
```
</td><td>Правила расчета</td></tr>
<tr><td>

```
PG_SPLIT_PROFILE_DIMENSIONS
```
</td><td>Размеры     (линейные единицы или % от толщины)</td></tr>
<tr><td>

```
PG_LENGTH
```
</td><td>Длина</td></tr>
<tr><td>

```
PG_NODES
```
</td><td>Узлы</td></tr>
<tr><td>

```
PG_ANALYTICAL_PROPERTIES
```
</td><td>Свойства аналитической модели</td></tr>
<tr><td>

```
PG_ANALYTICAL_ALIGNMENT
```
</td><td>Выравнивание аналитической модели</td></tr>
<tr><td>

```
PG_SYSTEMTYPE_RISEDROP
```
</td><td>Подъем/опуск</td></tr>
<tr><td>

```
PG_LINING
```
</td><td>Внутренняя изоляция</td></tr>
<tr><td>

```
PG_INSULATION
```
</td><td>Изоляционный слой</td></tr>
<tr><td>

```
PG_OVERALL_LEGEND
```
</td><td>Общая легенда</td></tr>
<tr><td>

```
PG_VISIBILITY
```
</td><td>Видимость</td></tr>
<tr><td>

```
PG_SUPPORT
```
</td><td>Опоры</td></tr>
<tr><td>

```
PG_RAILING_SYSTEM_SEGMENT_V_GRID
```
</td><td>Линии сетки V</td></tr>
<tr><td>

```
PG_RAILING_SYSTEM_SEGMENT_U_GRID
```
</td><td>Линии сетки U</td></tr>
<tr><td>

```
PG_RAILING_SYSTEM_SEGMENT_POSTS
```
</td><td>Стойки</td></tr>
<tr><td>

```
PG_RAILING_SYSTEM_SEGMENT_PATTERN_REMAINDER
```
</td><td>Остаток образца</td></tr>
<tr><td>

```
PG_RAILING_SYSTEM_SEGMENT_PATTERN_REPEAT
```
</td><td>Повтор образца</td></tr>
<tr><td>

```
PG_RAILING_SYSTEM_FAMILY_SEGMENT_PATTERN
```
</td><td>Образец сегмента (по умолчанию)</td></tr>
<tr><td>

```
PG_RAILING_SYSTEM_FAMILY_HANDRAILS
```
</td><td>Перила 1</td></tr>
<tr><td>

```
PG_RAILING_SYSTEM_FAMILY_TOP_RAIL
```
</td><td>Верхний поручень</td></tr>
<tr><td>

```
PG_CONCEPTUAL_ENERGY_DATA_BUILDING_SERVICES
```
</td><td>Модель энергопотребления - Инженерные сети здания</td></tr>
<tr><td>

```
PG_DATA
```
</td><td>Данные</td></tr>
<tr><td>

```
PG_ELECTRICAL_CIRCUITING
```
</td><td>Электросети - Создание цепей</td></tr>
<tr><td>

```
PG_GENERAL
```
</td><td>Общие</td></tr>
<tr><td>

```
PG_FLEXIBLE
```
</td><td>Адаптивный компонент</td></tr>
<tr><td>

```
PG_ENERGY_ANALYSIS_CONCEPTUAL_MODEL
```
</td><td>Аналитическая модель энергопотребления</td></tr>
<tr><td>

```
PG_ENERGY_ANALYSIS_DETAILED_MODEL
```
</td><td>Подробная модель</td></tr>
<tr><td>

```
PG_ENERGY_ANALYSIS_DETAILED_AND_CONCEPTUAL_MODELS
```
</td><td>Основная</td></tr>
<tr><td>

```
PG_FITTING
```
</td><td>Соединительные детали</td></tr>
<tr><td>

```
PG_CONCEPTUAL_ENERGY_DATA
```
</td><td>Концептуальное энергопотребление</td></tr>
<tr><td>

```
PG_AREA
```
</td><td>Площадь</td></tr>
<tr><td>

```
PG_ADSK_MODEL_PROPERTIES
```
</td><td>Свойства модели</td></tr>
<tr><td>

```
PG_CURTAIN_GRID_V
```
</td><td>Линии сетки V</td></tr>
<tr><td>

```
PG_CURTAIN_GRID_U
```
</td><td>Линии сетки U</td></tr>
<tr><td>

```
PG_DISPLAY
```
</td><td>Представление</td></tr>
<tr><td>

```
PG_ANALYSIS_RESULTS
```
</td><td>Результаты анализа</td></tr>
<tr><td>

```
PG_SLAB_SHAPE_EDIT
```
</td><td>Редактирование формы перекрытия</td></tr>
<tr><td>

```
PG_LIGHT_PHOTOMETRICS
```
</td><td>Фотометрические</td></tr>
<tr><td>

```
PG_PATTERN_APPLICATION
```
</td><td>Применение образца</td></tr>
<tr><td>

```
PG_GREEN_BUILDING
```
</td><td>Свойства экологически чистого здания</td></tr>
<tr><td>

```
PG_PROFILE_2
```
</td><td>Профиль 2</td></tr>
<tr><td>

```
PG_PROFILE_1
```
</td><td>Профиль 1</td></tr>
<tr><td>

```
PG_PROFILE
```
</td><td>Профиль</td></tr>
<tr><td>

```
PG_TRUSS_FAMILY_BOTTOM_CHORD
```
</td><td>Нижние пояса</td></tr>
<tr><td>

```
PG_TRUSS_FAMILY_TOP_CHORD
```
</td><td>Верхние пояса</td></tr>
<tr><td>

```
PG_TRUSS_FAMILY_DIAG_WEB
```
</td><td>Раскосные решетки</td></tr>
<tr><td>

```
PG_TRUSS_FAMILY_VERT_WEB
```
</td><td>Стойки</td></tr>
<tr><td>

```
PG_TITLE
```
</td><td>Шрифт заголовков</td></tr>
<tr><td>

```
PG_FIRE_PROTECTION
```
</td><td>Система пожаротушения</td></tr>
<tr><td>

```
PG_ROTATION_ABOUT
```
</td><td>Поворот вокруг оси</td></tr>
<tr><td>

```
PG_TRANSLATION_IN
```
</td><td>Перемещение по направлению оси</td></tr>
<tr><td>

```
PG_ANALYTICAL_MODEL
```
</td><td>Аналитическая модель</td></tr>
<tr><td>

```
PG_REBAR_ARRAY
```
</td><td>Набор арматурных стержней</td></tr>
<tr><td>

```
PG_REBAR_SYSTEM_LAYERS
```
</td><td>Слои</td></tr>
<tr><td>

```
PG_CURTAIN_GRID
```
</td><td>Сетка</td></tr>
<tr><td>

```
PG_CURTAIN_MULLION_2
```
</td><td>Импосты сетки 2</td></tr>
<tr><td>

```
PG_CURTAIN_MULLION_HORIZ
```
</td><td>Горизонтальные импосты</td></tr>
<tr><td>

```
PG_CURTAIN_MULLION_1
```
</td><td>Импосты сетки 1</td></tr>
<tr><td>

```
PG_CURTAIN_MULLION_VERT
```
</td><td>Вертикальные импосты</td></tr>
<tr><td>

```
PG_CURTAIN_GRID_2
```
</td><td>Сетка 2</td></tr>
<tr><td>

```
PG_CURTAIN_GRID_HORIZ
```
</td><td>Горизонтальная сетка</td></tr>
<tr><td>

```
PG_CURTAIN_GRID_1
```
</td><td>Сетка 1</td></tr>
<tr><td>

```
PG_CURTAIN_GRID_VERT
```
</td><td>Вертикальная сетка</td></tr>
<tr><td>

```
PG_IFC
```
</td><td>Параметры IFC</td></tr>
<tr><td>

```
PG_AELECTRICAL
```
</td><td>Электросети</td></tr>
<tr><td>

```
PG_ENERGY_ANALYSIS
```
</td><td>Расчет энергопотребления</td></tr>
<tr><td>

```
PG_STRUCTURAL_ANALYSIS
```
</td><td>Расчет несущих конструкций</td></tr>
<tr><td>

```
PG_MECHANICAL_AIRFLOW
```
</td><td>Механизмы - Расход</td></tr>
<tr><td>

```
PG_MECHANICAL_LOADS
```
</td><td>Механизмы - Нагрузки</td></tr>
<tr><td>

```
PG_ELECTRICAL_LOADS
```
</td><td>Электросети - Нагрузки</td></tr>
<tr><td>

```
PG_ELECTRICAL_LIGHTING
```
</td><td>Электросети - Освещение</td></tr>
<tr><td>

```
PG_TEXT
```
</td><td>Текст</td></tr>
<tr><td>

```
PG_VIEW_CAMERA
```
</td><td>Камера</td></tr>
<tr><td>

```
PG_VIEW_EXTENTS
```
</td><td>Границы</td></tr>
<tr><td>

```
PG_PATTERN
```
</td><td>Образец</td></tr>
<tr><td>

```
PG_CONSTRAINTS
```
</td><td>Зависимости</td></tr>
<tr><td>

```
PG_PHASING
```
</td><td>Стадии</td></tr>
<tr><td>

```
PG_MECHANICAL
```
</td><td>Механизмы</td></tr>
<tr><td>

```
PG_STRUCTURAL
```
</td><td>Несущие конструкции</td></tr>
<tr><td>

```
PG_PLUMBING
```
</td><td>Сантехника</td></tr>
<tr><td>

```
PG_ELECTRICAL
```
</td><td>Электросети</td></tr>
<tr><td>

```
PG_STAIR_STRINGERS
```
</td><td>Косоуры/Тетивы</td></tr>
<tr><td>

```
PG_STAIR_RISERS
```
</td><td>Подступенки</td></tr>
<tr><td>

```
PG_STAIR_TREADS
```
</td><td>Проступи</td></tr>
<tr><td>

```
PG_UNDERLAY
```
</td><td>Подложка</td></tr>
<tr><td>

```
PG_MATERIALS
```
</td><td>Материалы и отделка</td></tr>
<tr><td>

```
PG_GRAPHICS
```
</td><td>Графика</td></tr>
<tr><td>

```
PG_CONSTRUCTION
```
</td><td>Строительство</td></tr>
<tr><td>

```
PG_GEOMETRY
```
</td><td>Размеры</td></tr>
<tr><td>

```
PG_IDENTITY_DATA
```
</td><td>Идентификация</td></tr>
<tr><td>

```
INVALID
```
</td><td>Прочее</td></tr>
  </tbody>
</table>
</details>
