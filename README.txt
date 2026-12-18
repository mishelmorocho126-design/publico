SISTEMA ACADÉMICO - FLASK (LISTO PARA RENDER)

Archivos:
- app.py
- templates/index.html
- requirements.txt

PRUEBA EN TU COMPUTADORA:
1. Instala Python.
2. Abre una terminal en la carpeta del proyecto.
3. Ejecuta: python -m venv venv
4. Activa el entorno:
   Windows: venv\Scripts\activate
   macOS/Linux: source venv/bin/activate
5. Instala dependencias: pip install -r requirements.txt
6. Inicia la página: python app.py
7. Abre en el navegador: http://127.0.0.1:5000

Para probar con cuatro estudiantes:
- Ana: medio 8, fin 8, asistencia 95 (aprueba directamente).
- Luis: medio 8, fin 8, asistencia 60 (reprueba por faltas).
- María: medio 3, fin 4, asistencia 90 (reprueba por notas).
- Pedro: medio 6, fin 6, asistencia 90 y recuperación 8 (aprueba con recuperación).

PUBLICAR MÁS ADELANTE EN RENDER:
1. Sube estos archivos a un repositorio de GitHub.
2. En Render crea un nuevo servicio Web Service y conecta el repositorio.
3. Build Command: pip install -r requirements.txt
4. Start Command: gunicorn app:app
5. Opcional: configura SECRET_KEY con un valor largo y privado.
Render proporciona PORT automáticamente. La aplicación también lo lee al ejecutarse directamente.
No hay rutas locales de una computadora en el código.
