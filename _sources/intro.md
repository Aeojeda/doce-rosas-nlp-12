# NLP 1.2: De texto a representaciones vectoriales

**Actividad práctica — Seminario de Profundización I**
**Maestría en Estadística Aplicada · Universidad del Norte**
**Período 202610 · Prof. Dr. rer. nat. Humberto Llinás Solano**

---

## Objetivo

Construir un pipeline reproducible que convierta texto crudo en vectores numéricos
usando Bag-of-Words y TF-IDF, y analizar la similitud entre documentos
mediante conceptos de álgebra lineal.

## Corpus analizado

*Son Doce Rosas* — Lorenzo Antonio

Cada verso es tratado como un documento independiente, formando un corpus de 7 documentos.

| Doc | Verso |
|-----|-------|
| d1 | Son doce rosas que hablarán por mí |
| d2 | Son doce rosas que te gritan vuelve |
| d3 | Y cada una significa un mes llorándote |
| d4 | Son doce rosas que hablarán de ti |
| d5 | Del gran amor que para mí tú eres |
| d6 | Sé que sientes lo mismo por mí perdóname |
| d7 | Sin ti no sé qué hacer |

## Estructura del libro

| Capítulo | Contenido | Tiempo en video |
|----------|-----------|----------------|
| 1. Corpus | Descripción y justificación | 0–3 min |
| 2. Preprocesamiento | Pipeline de normalización | 3–8 min |
| 3. Bag-of-Words | DTM + vocabulario | 8–14 min |
| 4. TF-IDF | Matriz ponderada + comparativa | 14–20 min |
| 5. Similitud coseno | Matriz de similitud + análisis | 20–25 min |
| 6. One-Hot | Representación binaria + limitaciones | 25–28 min |
| 7. Resumen | Reflexión + estadísticas finales | 28–30 min |

## Reproducibilidad

```bash
pip install jupyter-book nltk pandas matplotlib seaborn scikit-learn numpy
jupyter-book build doce_rosas_book2/
start doce_rosas_book2/_build/html/index.html
```
