---
title: "Як збирати об'єкти для карти на Python: OpenStreetMap, Overture і перевірка даних"
description: "Як збирати об'єкти для карти на Python: водонапірні вежі з OpenStreetMap, запит до Overture Maps через DuckDB, карта folium, Excel і перевірка, чи правдиві дані."
date: 2027-01-02
image: /images/collect-map-objects/elevator_photo_before_after.jpg
discussion: https://github.com/Mission-analyzer/Mission-analyzer-python/discussions
---

Вишки, водонапірні вежі, елеватори: за ними пілот орієнтується на малій висоті. Щоб поставити їх на карту, їх спершу треба десь узяти. У цій статті показано, як зробити це на Python, з короткими скриптами, які можна запустити в себе. А ще про те, чому завантажити дані означає зробити лише половину роботи.

Приклади на Python перевірено 2 січня 2027 року, версія 3.13.

## Не розбирайте сторінку, запитайте карту

Збирати об'єкти зі сторінок сайту з картою немає сенсу. Дані, на яких побудовано більшість карт, можна отримати напряму:

| Джерело | Що дає | Як узяти |
|---|---|---|
| OpenStreetMap | усе, що нанесли волонтери, з докладними тегами | Overpass API, запит на один район |
| Overture Maps | будівлі, дороги та споруди всього світу в одному форматі | файли у хмарі, запит через DuckDB |
| Державні відкриті дані | реєстри, статистика, межі | файл із сайту розпорядника |

Для прикладів нижче знадобляться такі бібліотеки. У Windows:

```
python -m venv parser
parser\Scripts\activate
pip install requests shapely duckdb folium pandas openpyxl ijson
```

## Водонапірні вежі одного району

Цей скрипт запитує в OpenStreetMap водонапірні вежі, прибирає дублі, перевіряє координати й зберігає файл GeoJSON. Його можна відкрити в QGIS або на geojson.io.

```python
import json
import time
from pathlib import Path

import requests
from shapely.geometry import Point, box

API = "https://overpass-api.de/api/interpreter"
AREA = (50.00, 31.25, 50.25, 31.50)                  # південь, захід, північ, схід
RAW = Path("towers_raw.json")
OUT = Path("water_towers.geojson")

QUERY = f"""
[out:json][timeout:60];
(
  nwr["man_made"="water_tower"]{AREA};
  nwr["man_made"="tower"]["tower:type"="water"]{AREA};
);
out center tags;
"""

def download():
    if RAW.exists():                                 # уже завантажено: сервер не чіпаємо
        return json.loads(RAW.read_text(encoding="utf-8"))
    for attempt in range(4):
        r = requests.post(API, data={"data": QUERY}, timeout=90,
                          headers={"User-Agent": "my-parser/1.0"})
        if r.status_code == 200:
            RAW.write_text(r.text, encoding="utf-8")
            return r.json()
        time.sleep(10 * (attempt + 1))               # сервер зайнятий: чекаємо довше
    r.raise_for_status()

def main():
    south, west, north, east = AREA
    frame = box(west, south, east, north)            # у shapely спочатку довгота
    seen, features, dropped = set(), [], 0
    for el in download()["elements"]:
        pos = el.get("center", el)
        lon, lat = pos["lon"], pos["lat"]
        key = (round(lon, 4), round(lat, 4))         # ближче за ~10 м: та сама вежа
        if key in seen or not frame.covers(Point(lon, lat)):
            dropped += 1
            continue
        seen.add(key)
        features.append({"type": "Feature",
                         "geometry": {"type": "Point", "coordinates": [lon, lat]},
                         "properties": {"osm": f"{el['type']}/{el['id']}",
                                        "height": el.get("tags", {}).get("height")}})
    data = {"type": "FeatureCollection", "features": features}
    OUT.write_text(json.dumps(data, ensure_ascii=False, indent=1), encoding="utf-8")
    no_height = sum(f["properties"]["height"] is None for f in features)
    print(f"Веж: {len(features)}, відкинуто: {dropped}, без висоти: {no_height}")

main()
```

Результат:

```
Веж: 9, відкинуто: 1, без висоти: 9
```

Останнє число корисніше за перше. Висоти немає в жодної вежі, тож її доведеться шукати деінде або чесно написати, що вона умовна.

Зверніть увагу на запит: він шукає два різні теги. Ті самі речі на карті описують по-різному, і в розділі про перевірку видно, що буває, коли про це забути.

Щоб узяти свій район, змініть чотири числа в `AREA` і видаліть `towers_raw.json`. Великий район діліть на частини: сервер Overpass спільний і безплатний.

## Запит до цілого світу

Overture Maps завеликий, щоб завантажувати його заради одного міста. DuckDB читає просто з хмари лише потрібні шматки:

```python
import duckdb

con = duckdb.connect()
con.sql("INSTALL spatial; LOAD spatial; INSTALL httpfs; LOAD httpfs; SET s3_region='us-west-2'")
print(con.sql("""
    SELECT class, count(*) AS n
    FROM read_parquet('s3://overturemaps-us-west-2/release/2026-12-16.0/theme=base/type=infrastructure/*')
    WHERE bbox.xmin BETWEEN 31.25 AND 31.50 AND bbox.ymin BETWEEN 50.00 AND 50.25
    GROUP BY class ORDER BY n DESC LIMIT 5
"""))
```

Для квадрата під Києвом відповідь прийшла за 4 секунди: 366 опор ЛЕП, 76 парканів, 62 брами, 46 мостів і 41 причал.

Дата в адресі означає випуск даних. Нові виходять регулярно, а старі прибирають, тому візьміть актуальну дату на сайті Overture Maps.

Якщо величезний GeoJSON уже лежить на диску, не завантажуйте його в пам'ять цілком. `ijson` читає його по одному об'єкту:

```python
import ijson

n = 0
with open("big.geojson", "rb") as fh:
    for feature in ijson.items(fh, "features.item"):
        if feature["properties"].get("man_made") == "water_tower":
            n += 1
print("Веж:", n)
```

## Подивіться на результат на карті

Таблиця приховує помилки, а карта їх показує. Точку посеред моря видно одразу.

```python
import json

import folium

features = json.load(open("water_towers.geojson", encoding="utf-8"))["features"]
points = [f["geometry"]["coordinates"][::-1] for f in features]       # folium чекає широту першою

m = folium.Map()
for f, point in zip(features, points):
    height = f["properties"]["height"]
    folium.CircleMarker(point, radius=7, color="green" if height else "red", fill=True,
                        tooltip=f["properties"]["osm"]).add_to(m)
m.fit_bounds(points)
m.save("map.html")
print("Точок на карті:", len(points))
```

Відкрийте `map.html` у браузері. Карту можна рухати й наближати, а якщо навести курсор на точку, з'явиться її номер в OpenStreetMap.

![Водонапірні вежі біля Переяслава на карті folium](/images/collect-map-objects/water_towers_folium_map.jpg){: width="1280" height="1120"}
*Сім із дев'яти знайдених веж. Червоний колір: висота невідома. Карта © OpenStreetMap contributors*

## Чому даним не можна вірити на слово

Ось три випадки з нашої роботи над картою для Mission Analyzer.

### Дані були, але губилися

На карті України 8789 водонапірних веж, а програма не розпізнавала жодної. Вона шукала тег `man_made=tower`, а водонапірні вежі мають свій: `man_made=water_tower`. Повідомлення про помилку не було, програма просто мовчки їх пропускала.

**Висновок:** рахуйте не лише те, що знайшли, а й те, що відкинули, і переглядайте відкинуте.

### Дані були, але не ті

Автоматичний пошук знайшов в Україні 153 елеватори. Після об'єднання повторів і звірки із супутниковими знімками залишилося 112. Частина «силосів» виявилася паливними резервуарами: згори вони майже однакові.

![Силоси для зерна та резервуари в порту Роттердама, вигляд згори](/images/collect-map-objects/silos_vs_tanks.jpg){: width="1280" height="635"}
*1: силоси для зерна. 2: резервуари в порту Роттердама. Масштаб однаковий*

**Висновок:** підпис у базі ще не доказ. Хоча б частину записів перевірте очима.

### Дані були правильні, але неповні

Елеватор біля Переяслава давно є на карті. Але одинадцять його силосів були записані просто як будівлі, а ще п'яти серед будівель не було зовсім. Програма намалювала те, що їй дали: круглі будиночки з вікнами.

![Елеватор біля Переяслава: супутниковий знімок, до і після перевірки даних](/images/collect-map-objects/elevator_photo_before_after.jpg){: width="1280" height="1580"}
*1: супутниковий знімок. 2: що програма малювала за вихідними даними. 3: після перевірки*

**Висновок:** порівнюйте не лише окремі записи, а й загальну картину. Таблиця з одинадцяти рядків має правильний вигляд, доки не побачиш, що силосів шістнадцять.

## Перевірки, які зробить скрипт

```python
import pandas as pd

df = pd.DataFrame({"name": ["Вежа", "Вежа", "Труба", None],
                   "lat": [50.05, 50.05, 31.40, 50.12],
                   "lon": [31.40, 31.40, 50.05, 31.45]})

print("Дублі:", df.duplicated().sum())
print("Порожні назви:", df["name"].isna().sum())
outside = df[~(df["lat"].between(44, 53) & df["lon"].between(22, 41))]
print("Поза Україною:", len(outside))
```

Третій рядок показує найчастішу помилку в геоданих: широту й довготу переплутали місцями. У GeoJSON і `shapely` першою йде довгота, а люди й більшість карт пишуть спочатку широту.

Корисно також тримати прогалини на видноті. Цей скрипт дає кожному типу об'єктів свій аркуш в Excel, ставить дату в назву файлу й виносить усе без координат окремо:

```python
from datetime import date

import pandas as pd

df = pd.DataFrame([
    {"name": "Елеватор, Глобине",      "type": "елеватори", "lat": 49.39, "lon": 33.26},
    {"name": "Елеватор, Умань",        "type": "елеватори", "lat": None,  "lon": None},
    {"name": "Вежа, Ліски",            "type": "водонапірні вежі", "lat": 50.09, "lon": 31.49},
    {"name": "Міст через Трубіж",      "type": "мости", "lat": None, "lon": None},
])
df["Координати знайдено"] = df[["lat", "lon"]].notna().all(axis=1).map({True: "так", False: "ні"})

path = f"objects_{date.today():%Y-%m-%d}.xlsx"
with pd.ExcelWriter(path, engine="openpyxl") as book:
    df.to_excel(book, sheet_name="Усі", index=False)
    for kind, part in df.groupby("type"):
        part.to_excel(book, sheet_name=kind[:31], index=False)        # назва аркуша: до 31 знака
    missing = df[df["Координати знайдено"] == "ні"]
    missing.to_excel(book, sheet_name="Без координат", index=False)

print(path, pd.ExcelFile(path).sheet_names)
print("Без координат:", len(missing), "з", len(df))
```

Останній аркуш і є списком того, що ще треба знайти. А за файлами з датами видно, як дані змінюються від тижня до тижня.

## Де починається OSINT

OSINT означає розвідку за відкритими джерелами. Звучить гучно, але більша частина цієї роботи і є тим, що описано вище: зібрати відкриті дані та перевірити їх. Скрипт дає лише сировину. OSINT починається із запитання «звідки ми знаємо, що це правда?».

Перевірити треба чотири речі. Ось вони на прикладі того самого елеватора біля Переяслава:

1. **Джерело.** Хто опублікував це першим? Запис в OpenStreetMap зробив волонтер, тож поки що це лише припущення.
2. **Дата.** Коли це зафіксовано? На супутниковому знімку видно межу двох половин із різним світлом і кольором поля. Його склеєно зі зйомок різного часу, тому про конкретний день він не каже нічого.
3. **Місце.** Чи збігається те, що навколо? Берег річки, дорога вздовж поля та сині дахи стоять там, де й на карті.
4. **Друге підтвердження.** Чи є незалежне джерело іншого роду? Карту малювали люди, знімок зробив супутник, і обидва показують шістнадцять круглих силосів на тому самому місці.

Лише після цього запис потрапляє в довідник, а поруч із ним джерело й дата перевірки. Висоту силосів так не дізнатися, тому біля неї стоїть чесна позначка: «розрахована за діаметром».

Відкриті дані теж мають межі. Якщо щось можна знайти, це ще не означає, що його варто збирати й публікувати. Не складайте досьє на приватних людей. Не публікуйте розташування та пересування військових: в Україні за це передбачено кримінальну відповідальність, стаття 114-2 Кримінального кодексу.

## Якщо дані є лише на сайті

Іноді немає ні API, ні файлу для завантаження. Тоді сторінки таки доведеться розбирати:

| Ситуація | Бібліотека |
|---|---|
| звичайна сторінка | `requests` і `beautifulsoup4` |
| готова таблиця на сторінці | `pandas`, функція `read_html` |
| без JavaScript сторінка порожня | `playwright` |
| тисячі сторінок | `scrapy` |

Перш ніж починати, натисніть F12, відкрийте вкладку «Мережа» (Network) і оновіть сторінку. Часто сайт сам завантажує дані готовим JSON, і розбирати нічого не треба.

І кілька правил чемності:

- читайте `robots.txt` і умови сайту;
- робіть паузи та зберігайте завантажене на диск;
- якщо сайт просить увійти або довести, що ви людина, не обходьте це, а попросіть дані у власника;
- вказуйте джерело. Дані OpenStreetMap поширюються за ліцензією ODbL, і підпис там обов'язковий.

Докладний розбір усіх цих бібліотек є в [великому посібнику з парсингу на Python](https://g-news.com.ua/news/13-telekom-i-it/programmnoe-obespechenie/17966-parsing-na-python-rukovodstvo-s-primerami-kartami-i-osint.html) (російською).

## Що далі

Як зібрані об'єкти стають довідниками, розповідає стаття про [довідники орієнтирів](/posts/uav-simulator-landmark-catalogs.html) (англійською). А про те, як упізнавати за ними місцевість у польоті, є [окрема стаття](/uk/posts/line-features-uav-navigation.html).
