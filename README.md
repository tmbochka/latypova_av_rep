# Решение тестового задания

В [этом ноутбуке](final_solution.ipynb) лежит весь пайплайн обучения - анализ данных, построение новых признаков, обучение и упаковка для проверки на степике

# Результат

| Модель | NDCG@10 |
|---|---:|
| Локальная сортировка по `pctr` | 0,26284 |
| Локально | 0,32855 |
| На Stepik | **0,32019375** |

## Как запустить

1. Склонируйте репозиторий

 ```git clone https://github.com/tmbochka/latypova_av_rep.git```

2. В папке репозитория выполнить:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements.txt jupyterlab
   ```

3. Укажите путь к папке с файлами задания. В ней должны лежать `train.csv.gz`, `test.csv.gz`, `sample_submission.csv`, `packed_sample_submission.csv` и `pack_submission.py`. Замените путь в первой строке на свой и выполните обе команды в том же терминале.

   ```bash
   export AVITO_DATA_DIR="/путь/к/папке с файлами задания"
   jupyter lab final_solution.ipynb
   ```

3. В открывшемся JupyterLab выберите ядро **Python 3 (ipykernel)** и нажмите **Run → Run All Cells**. Дождитесь сообщения о проверке в последней ячейке. Первый запуск на CPU может занять десятки минут.
4. Ответ для степика лежат в папке `outputs/` в файле `submission-top10-v8.txt`. Исходные скоры находятся рядом в `submission-v8.csv`.
