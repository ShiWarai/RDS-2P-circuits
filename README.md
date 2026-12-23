# RDS-2P Circuits

Электрические схемы для робота [RDS-2P](https://github.com/ShiWarai/RDS-2P), разработанные для лабораторного или домашнего химического травления с использованием бытовой химии.


<table>
<tr>
<td align="center" valign="middle"><img src="https://github.com/user-attachments/assets/cc7b5c0c-264d-45e4-b962-a0f591341660" width="360" alt="Платы RDS-2P до перфорации"/></td>
<td align="center" valign="middle"><img src="https://github.com/user-attachments/assets/09b02b26-d9e5-437d-bdac-d344c5e16be7" width="360" alt="Плата RDS-2P первой версии"/></td>
</tr>
<tr>
<td><img src="https://github.com/user-attachments/assets/5b10a588-c1c3-4de4-9b5b-f27a3cd3c775" width="360" alt="Плата питания RDS-2P второй версии"/></td>
<td><img src="https://github.com/user-attachments/assets/319573de-e217-4ef0-99e8-39e0c1022fc2" width="360" alt="Плата коммутации моторов RDS-2P второй версии"/></td>
</tr>
</table>

## Готовые платы без травления

Не хочется травить плату в домашних условиях? В репозитории лежат готовые проекты **KiCad** в папке [`kicad/`](kicad/) — по одному на каждую плату (например, `kicad/RDS-2P Плата питания 2 слоя/`). Их можно открыть в KiCad, экспортировать в Gerber (`File → Fabrication Outputs → Gerbers`) и заказать заводское изготовление платы в любой службе прототипирования. Тогда травление не потребуется — достаточно будет распаять компоненты из таблиц ниже.

## Описание плат

- **Плата питания для RDS-2P** устанавливается в заднем отсеке робота и **питает** узлы робота.
- **Плата коммутации двигателей для RDS-2P** выполняет распределительную (силовую коммутационную) функцию и **сокращает количество** проводов.

## Компоненты

### Плата питания для RDS-2P

| Имя | Кол-во | Изображение | Примечание |
|-----|--------|-------------|------------|
| XT30U | 6 | <img src="assets/bom/xt30.svg" width="72" height="72" alt="XT30" /> | Лучше покупать парами |
| XY301V-A-5.0-2P | 3 | <img src="assets/bom/xy301.svg" width="72" height="72" alt="XY301" /> | Можно заменить на провода с разъёмами |
| BMS 2S 20A, защита Li-ion с балансировкой | 1 | <img src="assets/bom/bms2s.svg" width="72" height="72" alt="BMS 2S" /> | <a href="https://www.ozon.ru/product/bms-2s-20a-plata-zashchity-s-balansirovkoy-1sht-kontroller-zaryada-li-ion-batarey-s-balansirovkoy-1929224672/">Ozon</a> |
| DC-DC понижающий LM2596S, 8–40 V → 5 V | 2 | <img src="assets/bom/lm2596.svg" width="72" height="72" alt="LM2596" /> | <a href="https://www.ozon.ru/product/ponizhayushchiy-preobrazovatel-dc-dc-8-40v-na-5v-lm2596s-stabilizator-5v-2sht-2024449951/">Ozon</a> |

### Плата коммутации двигателей для RDS-2P

| Имя | Кол-во | Изображение | Примечание |
|-----|--------|-------------|------------|
| 5264-3AW (клеммник, 3 контакта) | 4 | <img src="assets/bom/5264-3aw.svg" width="72" height="72" alt="5264-3AW" /> |  |
| XT30U | 1 | <img src="assets/bom/xt30.svg" width="72" height="72" alt="XT30" /> | Лучше покупать парами |
| XY301V-A-5.0-2P | 1 | <img src="assets/bom/xy301.svg" width="72" height="72" alt="XY301" /> | Можно заменить на провода с разъёмами |
