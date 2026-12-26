# Simulador SJF no apropiativo

Aplicación web que simula el algoritmo de planificación de procesos **Shortest Job First (SJF)** en su forma no apropiativa, con operaciones de entrada y salida (E/S).

## En qué se basa

Cuando la CPU queda libre, SJF elige el proceso listo al que le queda la ráfaga más corta. Si hay empate, elige el que llegó antes. Al ser no apropiativo, ningún proceso nuevo interrumpe al que se está ejecutando: solo deja la CPU cuando termina o cuando inicia una operación de E/S.

Para cada proceso se indica:

- el tiempo de llegada
- la ráfaga de CPU
- las operaciones de E/S, si las tiene, con su inicio y su duración

La simulación muestra el diagrama de Gantt, la cola de procesos listos, la cola de E/S y estos tiempos, con sus promedios:

| Medida | Cálculo |
|---|---|
| Tiempo de espera (TEP) | fin − llegada − ráfaga − E/S |
| Tiempo de ejecución (TEjeP) | fin − llegada |

### Ejemplo

| Proceso | Llegada | Ráfaga | Se ejecuta | TEP | TEjeP |
|---|---|---|---|---|---|
| P1 | 0 | 7 | 0 – 7 | 0 | 7 |
| P2 | 2 | 4 | 8 – 12 | 6 | 10 |
| P3 | 4 | 1 | 7 – 8 | 3 | 4 |
| P4 | 5 | 4 | 12 – 16 | 7 | 11 |

Promedios: TEP = 4 y TEjeP = 8.

## Ejecución

Necesitas Python 3.12 o superior.

```bash
git clone https://github.com/Aree17/AlgoritmoPlanificacion.git
cd AlgoritmoPlanificacion/SimuladorAlgoritmoSJF_NoApropiativo
python -m venv venv
```

Activa el entorno virtual con `venv\Scripts\activate` en Windows o `source venv/bin/activate` en Linux y macOS. Después:

```bash
pip install "Django==6.0.1"
python manage.py migrate
python manage.py runserver
```

Abre <http://127.0.0.1:8000/>, registra los procesos e inicia la simulación.

## Código principal

- [`sjf.py`](SimuladorAlgoritmoSJF_NoApropiativo/simulador/sjf.py): el algoritmo
- [`views.py`](SimuladorAlgoritmoSJF_NoApropiativo/simulador/views.py): registro de procesos y simulación
- [`resultado.js`](SimuladorAlgoritmoSJF_NoApropiativo/simulador/static/js/resultado.js): visualización de las colas y del diagrama

## Equipo

- Arelys Ajila ([@Aree17](https://github.com/Aree17)): interfaz y visualización de los resultados y de la cola de listos
- Fabricio Ruiz ([@Michu117](https://github.com/Michu117))
- Douglas Carreño ([@Dougdree](https://github.com/Dougdree))
- Viviana Córdova ([@vivinaCordova](https://github.com/vivinaCordova))
