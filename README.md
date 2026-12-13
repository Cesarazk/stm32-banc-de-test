# Banc de test automatisé — STM32 Nucleo + BME280

Projet personnel **en cours**. Mesurer température, humidité et pression avec un
BME280 en I2C, transmettre les trames au PC en UART, et valider automatiquement
les mesures côté PC en Python.

## État
Démarré en décembre 2026. Version 1.0 visée pour mi-février 2027.

## Matériel
- NUCLEO-F401RE (STM32F401, Cortex-M4)
- Capteur BME280 (I2C, 3,3 V)
- Plaque d'essai, fils mâle-femelle

## Structure
- `firmware/` — code C embarqué
- `pc/` — script de test Python
- `exos/` — exercices de C