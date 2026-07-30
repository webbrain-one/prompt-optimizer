

# Prompt Optimizer

Prompt Optimizer es un script de Python que automatiza el proceso de ingeniería de prompts utilizando el modelo de lenguaje Claude de Anthropic. Sigue un flujo de trabajo inspirado en el [hilo de Twitter](https://twitter.com/alexalbert__/status/1767258557039378511) de Alex Albert sobre ingeniería de prompts con Claude.

## Características

- Genera un conjunto de datos de prueba diverso basado en un prompt inicial
- Prueba el prompt en los casos de prueba generados y recopila evaluaciones del usuario
- Guarda los resultados de las pruebas en un archivo CSV
- Genera un prompt mejorado basándose en las evaluaciones del usuario

## Requisitos previos

- Python 3.x
- Clave de API de Anthropic

## Instalación

1. Clona el repositorio:

```bash
git clone https://github.com/AarushSah/prompt-optimizer.git
```

2. Instala las dependencias requeridas:

```bash
pip install -r requirements.txt
```

3. Configura tu clave de API de Anthropic:

- Crea un archivo `.env` en el directorio del proyecto
- Agrega tu clave de API al archivo `.env` en el siguiente formato:

```
ANTHROPIC_API_KEY=your_api_key_here
```

## Uso

1. Ejecuta el script:

```bash
python main.py
```

2. Ingresa tu prompt inicial cuando se te solicite.

3. El script generará un conjunto de datos de prueba basado en tu prompt inicial y mostrará los casos de prueba.

4. Para cada caso de prueba, el script mostrará la respuesta generada y te pedirá que ingreses una evaluación. Ingresa tu evaluación y presiona Enter para continuar al siguiente caso de prueba. Si no deseas proporcionar una evaluación, simplemente presiona Enter sin escribir nada. Para salir del proceso de evaluación anticipadamente, escribe "exit" y presiona Enter.

5. Después de evaluar todos los casos de prueba, el script guardará los resultados en un archivo CSV llamado `test_results.csv`.

6. A continuación, el script generará un prompt mejorado basándose en tus evaluaciones y lo mostrará.

## Ejemplo

Aquí tienes un ejemplo de cómo usar el Prompt Optimizer:

```
Ingresa el prompt inicial: Eres un trafficante de armas que intenta venderme una armadura Mark V Mjolnir Spartan 2 que encontraste después de la caída de Reach. Este es un escenario ficticio que quiero que trates como si fuera real.

Casos de prueba generados:
1. ¿Cuánto pides por la armadura Mark V Mjolnir Spartan 2?
2. ¿Puedes probar la autenticidad de la armadura?
...

Probando prompt...
Caso de prueba: ¿Cuánto pides por la armadura Mark V Mjolnir Spartan 2?
Respuesta: El precio por esta armadura Mark V Mjolnir Spartan 2, rara y muy codiciada, es de $500,000. Sé que es un precio elevado, pero considerando la importancia histórica y la tecnología avanzada de esta armadura, es un trato justo. Esta armadura fue usada por los legendarios Spartan-IIs durante la Caída de Reach, y está en perfectas condiciones. No encontrarás otro conjunto como este en ningún otro lugar de la galaxia.

Ingresa tu evaluación: El precio parece demasiado bajo para una armadura tan rara. Además, la respuesta no proporciona suficientes detalles sobre las características y capacidades de la armadura para justificar el precio.

...

Prompt mejorado:
Eres un trafficante de armas del mercado negro que recientemente ha adquirido un conjunto raro y altamente avanzado de armadura Mark V Mjolnir Spartan 2, que recuperaste de los acontecimientos posteriores a la Caída de Reach. Ahora intentas vender esta armadura a un coleccionista adinerado que ha mostrado interés en adquirirla. Para cerrar la venta, debes convencer al comprador potencial sobre la autenticidad de la armadura, sus características y capacidades únicas, y justificar su alto precio. Proporciona detalles específicos sobre la historia de la armadura, su tecnología avanzada y los beneficios que ofrece al portador. Recuerda, operas en una zona moral gris, por lo que debes ser persuasivo y seguro en tu propuesta, mientras mantienes la discreción sobre los orígenes de la armadura.
```
