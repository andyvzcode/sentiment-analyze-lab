# Análisis de Sentimientos: del caos a los insights en 30 minutos

> Demo en vivo · **AWS User Group Santa Marta**

Material de la charla donde explico **análisis de sentimientos** comparando 3 métodos sobre los mismos datos: desde el enfoque manual de los años 2000 hasta NLP moderno y servicios en la nube.

**El caso real:** mensajes de personas buscando empleo en el mundo tech latinoamericano. Analizamos *cómo se sienten* — y mostramos la diferencia entre hacerlo a mano vs. con IA.

---

## Contenido del repositorio

| Archivo | Descripción |
|---------|-------------|
| `laboratorio_sentimientos.ipynb` | Notebook con el laboratorio completo: los 3 métodos, comparaciones y gráficas. |
| `charla_sentimiento.pptx` | Presentación que acompaña la demo. |

---

## Los 3 métodos

### Parte 1 — Método convencional (lexicon-based)
Así se hacía antes: diccionarios de palabras positivas y negativas, conteo manual.

- Se define una lista de `palabras_positivas` y `palabras_negativas`.
- Se cuenta cuántas aparecen en cada mensaje y se calcula un score.
- **Dónde falla:** no entiende contexto. Confunde el "no" escondido en pala**bras** como «me**no**s», empata un "bien" con un "otra vez" e ignora que el rechazo después de un "pero" pesa más.

### Parte 2 — NLP: pysentimiento + RoBERTuito
Un modelo BERT entrenado con **500 millones de tweets en español**.

- Usa [`pysentimiento`](https://github.com/pysentimiento/pysentimiento) con **RoBERTuito** (RoBERTa fine-tuned para español).
- Entiende contexto, jerga latina, sarcasmo y emociones compuestas — **sin escribir reglas**.
- Clasifica en `POS` / `NEG` / `NEU` con scores de confianza.
- Corre **local**: la primera vez descarga el modelo (~500 MB), después no necesita internet ni API.

### Parte 3 — Amazon Comprehend
Mismo problema, mismos mensajes, con NLP gestionado en la nube.

- `detect_sentiment` → POSITIVE / NEGATIVE / NEUTRAL / **MIXED** (detecta sentimientos mixtos).
- `detect_entities` → reconoce entidades (empresas, fechas, personas…).
- `detect_key_phrases` → extrae los temas clave de cada mensaje.
- Permite cruzar **sentimiento + tema** para sacar insights accionables.

El notebook cierra con una **comparación final de los 3 métodos** y gráficas de coincidencia entre ellos.

---

## Cómo ejecutarlo

### Opción A — Google Colab (recomendado para la demo)
El notebook está pensado para Colab (usa `google.colab.userdata` para las credenciales de AWS). Súbelo a [Colab](https://colab.research.google.com/) y ejecuta las celdas en orden.

### Opción B — Local (Jupyter)
```bash
pip install pysentimiento boto3 matplotlib numpy jupyter
jupyter notebook laboratorio_sentimientos.ipynb
```

> Si lo corres local, reemplaza el bloque de `google.colab.userdata` por tus credenciales mediante `aws configure` o variables de entorno.

### Requisitos para la Parte 3 (Amazon Comprehend)
- Cuenta de AWS con credenciales válidas (`AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`).
- Región `us-east-1`.
- Permisos para usar **Amazon Comprehend**.

---

## Conclusión de la charla

| Método | Reglas manuales | Entiende contexto | Sentimiento mixto | Costo |
|--------|:---:|:---:|:---:|:---:|
| Lexicon | ✋ Sí | ❌ No | ❌ No | Gratis |
| pysentimiento / RoBERTuito | ❌ No | ✅ Sí | ⚠️ Parcial | Gratis (local) |
| Amazon Comprehend | ❌ No | ✅ Sí | ✅ Sí | De pago (por uso) |

La idea no es que un método sea "el mejor", sino mostrar **el salto** que dan el NLP y los servicios de IA frente al conteo de palabras — y cuándo conviene cada uno.
