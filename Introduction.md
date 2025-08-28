# Welcome to the AI-powered-prosthesis-control wiki!

## **Predicción de intención muscular** 

### **Objetivo**: Predecir la intención (flexión, extensión, agarre medio).

Se busca entrenar un modelo para predecir la intención del usuario de activar un músculo (Bicep Braquial y Trícep Braquial) para controlar el movimiento de una prótesis, aunque estos músculos no controlan el agarre de manera natural, se busca reentrenar el sistema EMG + modelo predictivo para asociar ciertos patrones musculares con acciones protésicas deseadas (como agarre cerrado, medio y abierto).

**Clase de Agarre:**
| **Clase**  |  **Descripción** | 
|------------|------------------|
|Agarre cerrado|Contracción máxima – cerrar completamente la mano|
|Agarre medio |Contracción intermedia – cerrar parcialmente |
|Agarre abierto|Mano relajada o apenas cerrada – mínima contracción|

**Etiquetas:**
| | |
|--------|--------------|
|Clase 0 |Agarre Abierto|
|Clase 1 |Agarre Medio| 
|Clase 2| Agarre Cerrado |
|Clase 3 |Reposo |


