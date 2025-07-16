# Редактирование параметров
Команда позволяет, создавать, изменять и переименовывать параметры семейства.
При нажатии на кнопку появится диалоговое окно:\
<img width="730" height="740" alt="image" src="https://github.com/user-attachments/assets/b2fb36c1-28f0-40ed-b28c-7290b32ec00e" />\
В основном поле ввода можно вводить формулы по предложенному синтаксису, примеры которого отображаются при первом открытии данного окна.
Синтаксис следующий. Для создания нового параметра семейства:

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
      <td colspan="8">Пример создания параметра типа с типом данных "текст" в группе параметров "Строительство" с заданием значения параметра и формулы</td>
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
      <td colspan="7">NewParameterName;Text;i;PG_CONSTRUCTION;абв == "абв"</td>
    </tr>

    <tr>
      <td colspan="8">Пример создания параметра экземпляра с типом данных "целое" в группе параметров "Свойства модели" без задания значения параметра и формулы</td>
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
      <td colspan="7">NewParameter;Integer;i;PG_ADSK_MODEL_PROPERTIES</td>
    </tr>

    <tr>
      <td colspan="8">Пример создания параметра экземпляра с типом данных "типоразмер из семейства" категории Антураж в группе параметров "Прочее" с заданием значения параметра</td>
    </tr>
    <tr>
      <td>Пример значений полей:</td>
      <td>NewParameter</td>
      <td>FamilyType(OST_Entourage)</td>
      <td>t</td>
      <td>PG_IVALID</td>
      <td>FamilyName:FamilyType</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Пример записи:</td>
      <td colspan="7">NewParameter;FamilyType(OST_Entourage);t;PG_IVALID;FamilyName:FamilyType</td>
    </tr>

  </tbody>
</table>