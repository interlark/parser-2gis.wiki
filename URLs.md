Парсер поддерживает работу с несколькими типами ссылок.

## Поисковые ссылки
Основной вид ссылок, они указывают на результат поисковой выдачи и имеют следующий вид:
```
https://2gis.ru/<город>/search/<поисковый_запрос>
```
Например,
https://2gis.ru/moscow/search/Аптеки или https://2gis.ru/tula/search/Пряники

<details><summary>Демонстрация</summary>
  <div align="center">
    <img width="770" height="904" src="https://user-images.githubusercontent.com/20641837/185450601-4cee07c9-87e9-4c97-8e57-53869158ff44.gif" />
  </div>
</details>

<br />

Для запуска парсинга начиная с определённой страницы необходимо добавить номер страницы в URL:
```
https://2gis.ru/<город>/search/<поисковый_запрос>/page/<номер_страницы>
```
Например,
https://2gis.ru/moscow/search/Аптеки/page/11 или https://2gis.ru/tula/search/Пряники/page/42

## Организации внутри здания
Такие ссылки указывают на список организаций расположенных в определённом здании, имеют следующий вид:
```
https://2gis.ru/<город>/inside/<идентификатор_здания>
```
Например,
https://2gis.ru/novosibirsk/inside/141373143572328 или https://2gis.ru/perm/inside/2252435468892329

<details><summary>Демонстрация</summary>
  <div align="center">
    <img width="770" height="904" src="https://user-images.githubusercontent.com/20641837/185450586-51c82eaf-53ec-4f90-a802-e2d0b1f6d579.gif" />
  </div>
</details>

## Фирмы
Такие ссылки указывают на определённую организацию, имеют следующий вид:
```
https://2gis.ru/<город>/firm/<идентификатор_организации>
```
Например,
https://2gis.ru/perm/firm/70000001078702224 или https://2gis.ru/moscow/firm/4504127908381434