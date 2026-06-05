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

- estructura del modelo
 deployment/
│
├── app.py
├── model.pkl
├── requirements.txt
├── Dockerfile
└── README.md

-Codigo principal

- from fastapi import FastAPI
- import pandas as pd
- import joblib

- app = FastAPI()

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

- **Instrucciones de instalación:** git clone https://github.com/usuario/Prediccion-Inflacion-Colombia-ML.git
  
- Ingresar al proyecto:

cd Prediccion-Inflacion-Colombia-ML

- Crear entorno virtual:

python -m venv venv

- Activar entorno:

source venv/bin/activate

Instalar dependencias:

pip install -r requirements.txt

- **Instrucciones de configuración:** Instrucciones de configuración

Definir variables de entorno:

MODEL_PATH=model.pkl
PORT=8000

Verificar que el archivo del modelo exista:

model.pkl


- **Instrucciones de uso:** Ejecución local
uvicorn app:app --reload

Acceder a:

http://localhost:8000/docs

- Ejemplo de uso

Solicitud:

{
  "tasa_interes": 10.5,
  "desempleo": 9.2,
  "trm": 4200,
  "precio_petroleo": 82
}

- Respuesta:

{
  "inflacion_predicha": 5.8
}
Despliegue en producción
Crear cuenta en Render.
Conectar repositorio GitHub.
Seleccionar servicio Web Service.
Configurar:
Build Command:
pip install -r requirements.txt

- Start Command:
uvicorn app:app --host 0.0.0.0 --port $PORT 

- **Instrucciones de mantenimiento:** Monitoreo
Revisar logs semanalmente.
- Verificar tiempos de respuesta.
- Monitorear errores HTTP.
 Actualización del modelo
- Reentrenar el modelo.
- Generar nuevo archivo:
  
model.pkl
- Reemplazar archivo anterior.
- Realizar commit:
  
git add .
git commit -m "Actualización modelo producción"
git push origin main

 Render realizará redeploy automático.
- Escalabilidad
- Migrar a Render Starter o AWS EC2 cuando aumente el tráfico.
- Implementar caché para consultas frecuentes.
- Automatizar reentrenamiento mediante pipelines CI/CD.
