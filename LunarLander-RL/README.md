# Lunar Lander - Aprendizaje por Refuerzo

## 📌 Nombre y descripción del proyecto

Implementación del algoritmo **Deep Q-Network (DQN)** para resolver el entorno **LunarLander** mediante Aprendizaje por Refuerzo, utilizando Python sin librerías especializadas de RL.

El proyecto incluye diferentes experimentos para evaluar el efecto de los parámetros sobre el rendimiento del agente y encontrar la mejor configuración.

## 🛠️ Tecnologías utilizadas

- **Python:** lenguaje de programación principal.
- **TensorFlow / Keras:** implementación y entrenamiento de la red neuronal.
- **NumPy:** operaciones numéricas y manipulación de datos.
- **Matplotlib:** visualización de resultados y evolución de las puntuaciones.
- **Gymnasium:** entorno de simulación LunarLander.
- **Jupyter Notebook:** desarrollo, experimentación y documentación del código.

## 📂 Estructura del repositorio

```text
LunarLander-RL/
│
├── results/
│   ├── dqn_parameters1.txt
│   ├── dqn_scores1.png
│   ├── dqn_parameters2.txt
│   ├── dqn_scores2.png
│   └── ...
│
├── dqn_scores.png
├── grupo_9_modelo.keras
└── grupo_9_notebook.ipynb
```

### Descripción de los archivos y carpetas

- **`results/`**: carpeta que contiene los archivos de parámetros y las puntuaciones de los experimentos.
- **`dqn_parametersN.txt`**: archivo con los parámetros utilizados y la descripción de cada experimento.
- **`dqn_scoresN.png`**: gráfico con las puntuaciones obtenidas durante el entrenamiento de cada experimento.
- **`dqn_scores.png`**: gráfico de puntuaciones correspondiente al experimento con mejores resultados.
- **`grupo_9_modelo.keras`**: modelo neuronal entrenado que obtuvo el mejor rendimiento entre todos los experimentos realizados.
- **`grupo_9_notebook.ipynb`**: notebook de Jupyter que contiene la implementación y el entrenamiento del agente DQN correspondiente al experimento con mejores resultados, así como una comparación de su rendimiento con el resto de los experimentos realizados.

## 🚀 Instrucciones de uso

Para realizar nuevos experimentos y evaluar diferentes configuraciones del algoritmo DQN, seguir los siguientes pasos:

### 1. Configuración de los experimentos

Abrir el notebook `grupo_9_notebook.ipynb` y modificar los parámetros del algoritmo DQN de la celda **`Hyperparameters`** para realizar diferentes experimentos.

Se pueden probar distintas configuraciones de los parámetros con el objetivo de analizar su influencia en el rendimiento del agente.

Es importante documentar cada modificación en el campo `DESCRIPTION` del diccionario de parámetros `PARAMETERS` que se exportará junto con los resultados.

### 2. Uso de la red objetivo (Target Network)

El notebook permite realizar experimentos utilizando o prescindiendo de una red objetivo (*Target Network*).

- **Con Target Network:** mantener activa la línea `q_next_states` de la celda **`Class DQN`** y establecer `TARGET_NETWORK: True` en el diccionario de parámetros.
- **Sin Target Network:** comentar la línea `q_next_states`, descomentar la línea anterior y establecer `TARGET_NETWORK: False` en el diccionario de parámetros.

### 3. Identificación de los experimentos

Cada experimento debe identificarse mediante un número consecutivo.

Los archivos deben nombrarse siguiendo el formato:

| Experimento | Archivo de parámetros | Imagen de puntuaciones |
|---|---|---|
| 1 | `dqn_parameters1.txt` | `dqn_scores1.png` |
| 2 | `dqn_parameters2.txt` | `dqn_scores2.png` |
| 3 | `dqn_parameters3.txt` | `dqn_scores3.png` |
| N | `dqn_parametersN.txt` | `dqn_scoresN.png` |

### 4. Almacenamiento de los resultados

Guardar en la carpeta `results/` los siguientes archivos de cada experimento:

- `dqn_parametersN.txt`
- `dqn_scoresN.png`

### 5. Modelo con mejores resultados

El repositorio incluye `grupo_9_modelo.keras`, correspondiente al modelo neuronal obtenido en el experimento con mejor rendimiento.
Asimismo, `grupo_9_notebook.ipynb` contiene el desarrollo de dicho experimento y una comparación de sus resultados con los obtenidos en los demás experimentos.

### 6. Evaluación de un modelo previamente entrenado (Testing)

Si se desea utilizar en una ejecución posterior el modelo o agente guardado como resultado de un experimento, **no es necesario volver a realizar el entrenamiento**.

Para ello, se puede ejecutar directamente la celda **`Testing Program`** del notebook, que importa y carga el modelo previamente guardado para realizar las pruebas y evaluar su rendimiento en el entorno LunarLander.
