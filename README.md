# 🎮 Dota 2 Match Analyzer

Analizador de partidas de Dota 2 que utiliza la API de OpenDota para obtener estadísticas y calcular el MVP (Most Valuable Player) de cada partida mediante un algoritmo de impacto personalizado.

## 🚀 Características

- **Conexión a OpenDota API**: Obtiene datos en tiempo real de partidas de Dota 2
- **Cálculo de MVP**: Algoritmo personalizado que evalúa el impacto de cada jugador
- **Modo Fallback**: Sistema de datos simulados para demos sin conexión
- **Análisis con Pandas**: Procesamiento eficiente de datos con DataFrames
- **Interfaz CLI amigable**: Resultados visuales con emojis y formato claro

## 📋 Requisitos

- Python 3.8 o superior
- pip (gestor de paquetes de Python)

## 🔧 Instalación

1. Clona este repositorio:
```bash
git clone https://github.com/LordFeitan/Dota-2-Match-Analyzer.git
cd Dota-2-Match-Analyzer
```

2. Instala las dependencias:
```bash
pip install -r requirements.txt
```

## 💻 Uso

Ejecuta el script principal:
```bash
python main.py
```

### Personalizar el ID de partida

Edita el archivo `main.py` y modifica la variable `MATCH_ID_EJEMPLO`:

```python
MATCH_ID_EJEMPLO = "8678212132"  # Cambia por el ID de tu partida
```

## 📊 Fórmula de Impacto

El MVP se calcula usando la siguiente fórmula:

```
Impacto = (Kills × 100) + (Assists × 50) + GPM - (Deaths × 80)
```

Donde:
- **Kills**: Asesinatos del jugador
- **Assists**: Asistencias del jugador
- **GPM**: Gold Per Minute (oro por minuto)
- **Deaths**: Muertes del jugador

## 📦 Dependencias

- `requests==2.31.0` - Peticiones HTTP a la API
- `pandas==2.1.4` - Análisis y manipulación de datos
- `numpy==1.26.2` - Operaciones numéricas

## 🔍 Ejemplo de Salida

```
>> Iniciando sistema de análisis...
>> Conectando a OpenDota API para partida: 8678212132...
>> Datos descargados correctamente [OK]
>> Procesando DataFrame de jugadores...

========================================
 ANÁLISIS DE PARTIDA: 8678212132
========================================
🏆 MVP DETECTADO: kick/lordfeitan
🦸 Hero ID: 21
💰 GPM: 498
⚔️  KDA: 13/1/13
📊 Impacto Calculado: 2368
----------------------------------------
```

## 🛠️ Estructura del Proyecto

```
app-dota/
│
├── main.py              # Script principal
├── requirements.txt     # Dependencias del proyecto
└── README.md           # Este archivo
```

## 🌐 API Utilizada

Este proyecto utiliza la [OpenDota API](https://docs.opendota.com/), una API pública y gratuita para obtener datos de Dota 2.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Si tienes ideas para mejorar el algoritmo de MVP o agregar nuevas características:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📝 Notas

- El sistema incluye un modo fallback con datos simulados que se activa automáticamente si la API no está disponible
- Los datos simulados son útiles para demostraciones y pruebas sin conexión
- El timeout de las peticiones HTTP está configurado a 5 segundos

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

## 👤 Autor

Creado para análisis de partidas de Dota 2 y contenido educativo.

---

⭐ Si este proyecto te fue útil, considera darle una estrella en GitHub
