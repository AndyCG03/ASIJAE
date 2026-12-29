<p align="center">
  <img src="https://raw.githubusercontent.com/AndyCG03/andy_clemente_portfolio/main/public/projects/card-asijae.webp" alt="ASIJAE" width="100%">
</p>

<h1 align="center">ASIJAE</h1>

<p align="center">Asistente de consultas de la CUJAE con scikit-learn y TF-IDF</p>

ASIJAE es una aplicación de escritorio que responde preguntas sobre la Universidad Tecnológica de La Habana «José Antonio Echeverría» (CUJAE): matrícula, becas, comedores, transporte, lugares y eventos.

## Cómo funciona

1. Vectoriza las preguntas conocidas con TF-IDF (*Term Frequency – Inverse Document Frequency*).
2. Compara la consulta con cada una mediante la similitud del coseno.
3. Devuelve la respuesta de la pregunta más parecida, siempre que supere el umbral de similitud.

La aplicación también puede graficar el resultado con Matplotlib para mostrar cómo trabaja TF-IDF.

El asistente solo conoce los temas de su base de preguntas y suele equivocarse fuera de ellos. La sección «Preguntas frecuentes» muestra lo que puede responder.

## Capturas

**Pantalla principal**

![Pantalla principal de ASIJAE](https://github.com/user-attachments/assets/a014f979-a8fb-4ead-847b-17cf6491f464)

**Consulta con gráfico**

![Consulta con el gráfico de TF-IDF](https://github.com/user-attachments/assets/1eb0a3e3-0ce8-42a8-907a-c5fda4e62c13)

**Ventana emergente**

![Ventana emergente](https://github.com/user-attachments/assets/f8819c9c-dc63-4b32-b962-4641ce25fa99)

El repositorio incluye un [video de uso](Video%20de%20uso.mp4).

## Tecnologías

| Uso | Biblioteca |
|---|---|
| Vectorización y similitud | scikit-learn |
| Interfaz | Tkinter y Pillow |
| Gráficos | Matplotlib |
| Sonido | Pygame |

## Ejecutar

```bash
pip install -r requirements.txt
python main.py
```

## Contexto

Proyecto de segundo año de Ingeniería Informática para la asignatura optativa de Python. Tutora: Lic. Sheila Leyva Sánchez.

---

<p align="center">
  <sub>Desarrollado por <a href="https://andyclemente.com"><b>Andy Clemente Gago</b></a><br>
  <a href="https://andyclemente.com">andyclemente.com</a> · <a href="https://github.com/AndyCG03">GitHub</a> · <a href="https://www.linkedin.com/in/andy-clemente-gago/">LinkedIn</a></sub>
</p>
