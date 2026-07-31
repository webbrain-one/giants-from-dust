

# Gigantes del Polvo

Aprende modelos modernos de IA paso a paso, desde lo básico hasta GPT.  
Este repositorio es amigable para principiantes y explica cada concepto de manera sencilla.

## Notas de Excalidraw (Comienza Aquí)

Puedes ver las notas visuales en Excalidraw:

1. Descarga `giant-from-dust.excalidraw.excalidraw`
2. Abre [Excalidraw](https://excalidraw.com/)
3. Haz clic en **Importar** y selecciona el archivo
4. Obtendrás las notas/diagramas completos

También incluido: `giant-from-dust.excalidraw.md` (exportación en markdown de las mismas notas).

## Ruta de Aprendizaje

Los cuadernos (notebooks) están organizados por tema en un orden sugerido:

### 1. Redes Neuronales — `notebooks/01-neural-networks/`
| Notebook | Descripción |
|----------|-------------|
| [neural-network-from-scratch.ipynb](notebooks/01-neural-networks/neural-network-from-scratch.ipynb) | Red neuronal solo con NumPy — XOR, paso hacia adelante, retropropagación, comparación con PyTorch |

### 2. Atención (Attention) — `notebooks/02-attention/`
| Notebook | Descripción |
|----------|-------------|
| [text-to-attention.ipynb](notebooks/02-attention/text-to-attention.ipynb) | Tokenización, incrustaciones (embeddings), codificación posicional, atención desde cero |
| [text-to-attention-with-embeddings.ipynb](notebooks/02-attention/text-to-attention-with-embeddings.ipynb) | Flujo completo: texto → tokens → incrustaciones (embeddings) → atención |

### 3. GPT — `notebooks/03-gpt/`
| Notebook | Descripción |
|----------|-------------|
| [gpt-from-scratch.ipynb](notebooks/03-gpt/gpt-from-scratch.ipynb) | Implementación de GPT desde cero (Tiny Shakespeare) |
| [modern-gpt-llm.ipynb](notebooks/03-gpt/modern-gpt-llm.ipynb) | LLM moderno — RMSNorm, SwiGLU, RoPE, GQA |
| [gpt-minimal.ipynb](notebooks/03-gpt/gpt-minimal.ipynb) | Esqueleto mínimo de GPT |

### 4. Agentes — `notebooks/04-agents/`
| Notebook | Descripción |
|----------|-------------|
| [api-to-agents.ipynb](notebooks/04-agents/api-to-agents.ipynb) | De llamadas a API a agentes con OpenRouter |

### Guía Moderna de GPT (JSX Interactivo)

| Archivo | Descripción |
|------|-------------|
| [modern_gpt_complete_guide.jsx](modern_gpt_complete_guide.jsx) | Visualización interactiva — Tokenizador BPE, incrustaciones, atención, recorrido por la arquitectura de GPT |

## Primeros Pasos

1. Clona el repositorio
2. Abre cualquier notebook en Jupyter o [Google Colab](https://colab.research.google.com) (los cuadernos incluyen insignias de Colab)
3. Ejecuta las celdas en orden — cada una se basa en la anterior

## Ejecutar la Guía Moderna de GPT (`modern_gpt_complete_guide.jsx`)

La guía interactiva de GPT es un componente de React. Para ejecutarla:

1. **Instalar dependencias** — desde la raíz del repositorio, crea una app de React con Vite:
   ```bash
   npm create vite@latest gpt-guide-app -- --template react
   cd gpt-guide-app && npm install
   ```

2. **Copiar el componente** dentro de la app:
   ```bash
   cp ../modern_gpt_complete_guide.jsx src/App.jsx
   ```
   (Ejecútalo desde dentro de `gpt-guide-app`; ajusta la ruta si tu configuración es diferente.)

3. **Ejecutar el servidor de desarrollo**:
   ```bash
   npm run dev
   ```

   Abre la URL que se muestra en la terminal (ej. `http://localhost:5173`) en tu navegador.

## Requisitos

- **Notebooks:** Python 3, Jupyter, NumPy, PyTorch (para los notebooks de GPT), tiktoken (para los notebooks de atención)
- **Guía Moderna de GPT (JSX):** Node.js y npm
