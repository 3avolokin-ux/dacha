# Дача в Нягани — сайт инструкций

Статический сайт для GitHub Pages: пошаговая 3D-инструкция по ремонту дома 6 × 6.

## Структура

```
index.html              «Инструкция»: 3D-модель дома + разделы ремонта
pol/index.html          Пол (шаги 2–12)
terrasa/index.html      Терраса (шаги 13–16)
svai/index.html         Сваи (шаг 1, пройденный этап)
dokumentaciya/          заглушка
materialy/              заглушка
instrumenty/            заглушка
instrukciya/index.html  полная 3D-инструкция (автономная)
model/index.html        3D-модель сруба
album/*.pdf             PDF для печати
```

## Публикация

Settings → Pages → Deploy from a branch → main / (root). Файл `.nojekyll` уже есть.

## Обновить

```bash
python3 build_3d.py
python3 build_github.py
```

Исходники 3D — в `.build-3d/`.
