# Despliegue de modelos

## Infraestructura

- **Nombre del modelo:** Modelo Predictivo de Inflación en Colombia - XGBoost Regressor
- **Plataforma de despliegue:** API REST desarrollada con FastAPI.
Contenerización mediante Docker.
Despliegue en Render Cloud.
Repositorio de código en GitHub.
- **Requisitos técnicos:** Software
Python 3.11
FastAPI 0.115+
Uvicorn 0.30+
Scikit-Learn 1.5+
Pandas 2.2+
NumPy 2.0+
Joblib 1.4+
Hardware mínimo
CPU: 1 vCPU
RAM: 512 MB
Disco: 1 GB
Dependencias
fastapi
uvicorn
pandas
numpy
scikit-learn
joblib
xgboost
- **Requisitos de seguridad:** Acceso mediante HTTPS.
Validación de parámetros de entrada.
Restricción de tipos de datos.
Variables sensibles almacenadas como variables de entorno.
Control de versiones mediante GitHub.
- **Diagrama de arquitectura:**
Usuario
   │
   ▼
FastAPI REST API
   │
   ▼
Modelo XGBoost (.pkl)
   │
   ▼
Predicción de Inflación
   │
   ▼
Respuesta JSON

## Código de despliegue

- **Archivo principal:** app.py
- 
- estructura del modelo
 deployment/
│
├── app.py
├── model.pkl
├── requirements.txt
├── Dockerfile
└── README.md

-Codigo principal
from fastapi import FastAPI
import pandas as pd
import joblib

app = FastAPI()

model = joblib.load("model.pkl")

@app.post("/predict")
def predict(data: dict):

    df = pd.DataFrame([data])

    prediction = model.predict(df)

    return {
        "inflacion_predicha": float(prediction[0])
    }

- **Rutas de acceso a los archivos:**
  
| Archivo          | Ruta               |
| ---------------- | ------------------ |
| Modelo entrenado | ./model.pkl        |
| Aplicación       | ./app.py           |
| Dependencias     | ./requirements.txt |

- **Variables de entorno:**
MODEL_PATH=model.pkl
ENVIRONMENT=production
PORT=8000

## Documentación del despliegue

- **Instrucciones de instalación:** (instrucciones detalladas para instalar el modelo en la plataforma de despliegue)
- **Instrucciones de configuración:** (instrucciones detalladas para configurar el modelo en la plataforma de despliegue)
- **Instrucciones de uso:** (instrucciones detalladas para utilizar el modelo en la plataforma de despliegue)
- **Instrucciones de mantenimiento:** (instrucciones detalladas para mantener el modelo en la plataforma de despliegue)
