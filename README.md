# Simulador de riesgo crediticio

App de Streamlit que estima la probabilidad de que un cliente deje de pagar un préstamo. El modelo es un Random Forest entrenado con datos históricos de préstamos.

## Tecnologías

- Python 3.11
- Streamlit
- Scikit-learn
- Pandas y NumPy
- Joblib
- Docker

## Archivos

- `Riesgo_crediticio.py`: limpieza de datos, entrenamiento y evaluación del modelo.
- `Riesgo_crediticio_app.py`: interfaz de la app.
- `modelo_riesgo.pkl` y `columnas_modelo.pkl`: modelo entrenado y lista de variables que usa.

## Entrenamiento

El script usa préstamos con estado *Fully Paid* (pagados) y *Charged Off* o *Default* (incumplidos). Rellena con la mediana el DTI y el ingreso anual faltantes, convierte el grado de A a G en números del 1 al 7 y entrena un Random Forest de 100 árboles. Si la probabilidad de default supera 0.60, el préstamo se clasifica como incumplido.

El entrenamiento necesita el archivo `BD-2007-2018.csv` en la misma carpeta. Ese archivo no está en el repositorio.

```bash
python Riesgo_crediticio.py
```

## Ejecución

Local:

```bash
pip install -r requirements.txt
streamlit run Riesgo_crediticio_app.py
```

Con Docker:

```bash
docker build -t simulador-riesgo .
docker run -p 8501:8501 simulador-riesgo
```

Luego abre http://localhost:8501.

Es un proyecto de práctica, no una herramienta para aprobar créditos.
