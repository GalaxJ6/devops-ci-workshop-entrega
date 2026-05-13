# Correcciones

**Integrantes:**
- Nombre 1
- Nombre 2

## Error 1
- **Archivo:** app.py
- **Problema:** El endpoint `/` devolvía `status: "running"` cuando debía retornar `status: "ok"`.
- **Solución:** Cambié `{"status": "running", ...}` por `{"status": "ok", ...}`.

## Error 2
- **Archivo:** app.py
- **Problema:** El endpoint Prometheus estaba definido en `/metric` pero los tests y la configuración usan `/metrics`.
- **Solución:** Cambié la ruta de `@app.route('/metric')` a `@app.route('/metrics')`.

## Error 3
- **Archivo:** app.py
- **Problema:** El endpoint `/health` no devolvía `uptime_seconds`, un campo requerido por el test.
- **Solución:** Añadí `uptime_seconds` con `time.time() - psutil.boot_time()`.

## Error 4
- **Archivo:** Dockerfile
- **Problema:** La imagen base no era optimizada y el puerto expuesto debía ser `5000`.
- **Solución:** Cambié `python:3.11` por `python:3.11-slim` y mantuve `EXPOSE 5000`.

## Error 5
- **Archivo:** docker-compose.yml
- **Problema:** El servicio `api` mapeaba el puerto `5000` al `5001`, lo que era inconsistente con la app y con el pipeline.
- **Solución:** Cambié `"5000:5001"` por `"5000:5000"`.

## Error 6
- **Archivo:** prometheus.yml
- **Problema:** En Docker Compose el target apuntaba a `localhost:5000` y la ruta a `/metric`.
- **Solución:** Cambié el target a `api:5000` y la ruta a `/metrics`.

## Error 7
- **Archivo:** requirements.txt
- **Problema:** No estaba instalada la dependencia `pytest`, necesaria para ejecutar los tests en el pipeline.
- **Solución:** Añadí `pytest==8.0.0`.
