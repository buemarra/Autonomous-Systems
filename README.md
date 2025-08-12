## Agentes de Utiliad: BDI Agent
- Estructura BDI (Creencias-Deseos-Intenciones)

### El núcleo del sistema sigue el modelo BDI:

#### Belief (Creencias):
- current_position: Posición actual del drone
- environment_map: Mapa del entorno (obstáculos, áreas libres y objetivo)
- q_table: Tabla Q que almacena el conocimiento aprendido
- Registro de recompensas y estados visitados

#### Desire (Deseos):
- primary: Objetivo principal (alcanzar el objetivo)
- secondary: Objetivos secundarios (evitar obstáculos, minimizar pasos)

#### Intention (Intenciones):
- current_plan: Secuencia de acciones planeadas
- learning_strategy: Estrategia de aprendizaje (Q-Learning)

### Proceso de Decisión
El agente sigue este flujo:

1. Percepción: Actualiza sus creencias con la posición actual y recompensas
-  Deliberación:
-  Usa ε-greedy para balancear exploración/explotación
-  Durante exploración (_explore), evita obstáculos inteligentemente
-  Durante explotación (_exploit), usa la Q-table para decisiones óptimas
-  Aprendizaje: Actualiza la Q-table usando la ecuación de Q-Learning

2. Mecanismo de Aprendizaje
- Q-Learning mejorado:
- Learning rate adaptativo (decrece con el tiempo)
- Decaimiento de ε para reducir exploración gradualmente
- Heurística de distancia para acelerar convergencia

3. Entrenamiento y Evaluación
- Entrena durante 2000 episodios
- Evalúa el rendimiento con 100 episodios de prueba
- Calcula métricas clave:
- Tasa de éxito
- Pasos promedio para alcanzar el objetivo
- Tiempo de ejecución
- Utilidad promedio

4. Visualización
- Muestra trayectorias óptimas en un gráfico 2D
- Destaca obstáculos, objetivo y camino recorrido
- Proporciona tablas con métricas de rendimiento

5. Flujo Principal
- El sistema ofrece un menú interactivo para:
- Ejecutar el agente BDI con Q-Learning
- Visualizar resultados
- Salir del sistema

6. Beneficios Clave
- Arquitectura modular que separa claramente conocimiento (BDI) de mecanismos de aprendizaje
- Toma de decisiones explicable: Podemos rastrear cómo las creencias afectan las decisiones
- Balance inteligente entre exploración y explotación
- Adaptabilidad mediante learning rate variable


