# Test 10 — Experimento controlado en PyTorch

**Juan Tapia Cerrudo — Herramientas Computacionales para Ingeniería II (USACH)**

## Reproducción
1. Descomprimir el ZIP. En Colab, subir `inicio_experimento_test10.ipynb` y `datos_experimento_test10.csv` al directorio de trabajo (habitualmente /content). En VS Code, abrir el notebook desde la carpeta descomprimida y seleccionar un kernel de Python.
2. En un entorno local, instalar Python 3.12 (ejecución de referencia), PyTorch CPU y las dependencias:
   ```bash
   python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
   python -m pip install numpy pandas matplotlib ipykernel
   ```
3. Ejecutar todas las celdas, en orden. Se regeneran `metricas.json`, `curvas.png` y `predicciones_test.csv`. El notebook incluye las salidas de la corrida de referencia. Diferencias numéricas pequeñas pueden aparecer entre versiones; consultar las versiones exactas en el JSON.
4. El informe adapta la plantilla LaTeX del curso. Compilar `pdflatex borrador_informe.tex`, luego `biber borrador_informe` (si se dispone de biblatex) o `bibtex borrador_informe` (alternativa natbib cuando no está instalado biblatex), y repetir pdflatex dos veces. Mantener juntos `borrador_informe.tex`, `main_sections.tex`, `version.tex`, `bibfile.bib` y `figures/curvas.png`. El PDF entregado fue compilado con la alternativa natbib/BibTeX (formato autor-año), ya que no se disponía de Biber. Si se regenera la curva, copiar el nuevo `curvas.png` a `figures/curvas.png` antes de recompilar.

## Protocolo
- Semilla 2026, partición por viga: 12/4/4 vigas (60/20/20 observaciones); IDs en el JSON.
- Entradas L, b, h, E, P en SI; objetivo flecha en mm. Estandarización de entradas y objetivo ajustada exclusivamente con train.
- MLP de una capa oculta: A de 16 neuronas y B de 64; misma ReLU, MSE, Adam (0.003), 400 épocas, lote completo (60).
- Decisión por RMSE de validation al final de 400 épocas, sin ajustar a test.
- Euler–Bernoulli para voladizo: flecha = 1000 PL³/(3EI), I = bh³/12, sin consultar la etiqueta.
- Dos errores importantes de B de distintas vigas, identificados en evaluación final.
- Los datos fueron suministrados por el curso y son sintéticos analíticos con cortante, no ANSYS ni mediciones experimentales.

## Archivos
- Notebook ejecutado, dataset original, curvas de aprendizaje, métricas y predicciones test.
- Fuente LaTeX, bibliografía BibTeX, referencia del commit y README.
- Las métricas del informe corresponden a los archivos generados por esta corrida.
- Asistencia de ChatGPT declarada en el informe. Las métricas se obtuvieron ejecutando el código.
