***NovaRetail+: análisis del ingreso anual***

**Resumen ejecutivo**

El ingreso anual promedio por cliente es de 36,59 y la mediana de 30,71. Al menos el 25 % de los clientes registra un ingreso de 0.
compras_mes es el factor más fuertemente asociado con el ingreso anual generado con el metodo Pearson de 0,97. Le siguen, a gran distancia, las visitas mensuales de 0,34 y el gasto en publicidad dirigida  0,20.

<img width="652" height="463" alt="imagen" src="https://github.com/user-attachments/assets/e659d5f2-10e5-43e3-a223-a095a9c94ed6" />

Las demás variables numéricas y binarias analizadas muestran asociaciones lineales muy débiles o casi nulas. Estos resultados no demuestran causalidad. Antes de decidir con base en las compras, conviene confirmar si el ingreso se calcula a partir de ellas.
Objetivo, datos y metodología

El objetivo es responder qué factores del comportamiento del cliente están más fuertemente asociados con el ingreso anual generado. El análisis apoya al equipo de Crecimiento y retención de NovaRetail+, para el cierre de 2024.

• Datos: 15.000 registros y 12 columnas, sin valores nulos. El 13,93 % de los clientes es premium y el 15,07 % abandonó la plataforma.
• Preparación: edad se convirtió a número entero.
• Métodos: Pearson para relaciones lineales y punto-biserial para pares numérico-binario.
• Apoyo visual: mapa de calor y diagramas de dispersión.

1. Las compras son la asociación más fuerte
 
Los clientes con más compras mensuales tienden a generar más ingreso anual con una correlacion de 0,97. Esta relación podría ser casi automática si el ingreso se calcula a partir de las compras. Implicación: validar la definición de ambas variables antes de usar las compras como factor explicativo o predictor.

2. Las visitas acompañan al ingreso

La asociación entre visitas e ingreso es positiva y moderada de (0,34), con dispersión visible en el diagrama. No podemos afirmar que aumentar las visitas eleve el ingreso. Implicación: evaluar con un experimento las acciones para atraer visitas.

4. La publicidad se asocia débilmente con el ingreso

A mayor gasto en publicidad dirigida, el ingreso tiende a ser ligeramente mayor (0,20). Este resultado no demuestra que la publicidad genere ingreso ni que sea rentable. Implicación: medir su efecto antes de ampliar el presupuesto.

Variables con poca asociación con el ingreso
La pertenencia premium (punto-biserial 0,093) y el abandono (−0,003) apenas se asocian con el ingreso anual. La satisfacción, la edad y el nivel de ingreso del cliente también muestran asociaciones lineales muy débiles, como indica la gráfica.

**Limitaciones**

• El análisis es correlacional y no demuestra causalidad.
• No se controlan campañas, promociones ni antigüedad del cliente.
• El dataset no incluye fechas, por lo que no permite saber qué cambió primero ni formar cohortes por fecha de registro.
• Hay 207 clientes con nivel_ingreso exactamente en 8000, un valor que requiere validación.

**Recomendaciones y próximos pasos**

1.  Validar los datos: confirmar cómo se calcula ingreso_anual, qué periodo cubre compras_mes y qué representa el valor 8000 en nivel_ingreso.
3.  Segmentar: comprobar si las asociaciones con el ingreso anual cambian por region, tipo_dispositivo y miembro_premium. Analizar también por separado los clientes con ingreso cero.
4.  Hacer una prueba piloto que asigne al azar niveles de publicidad dirigida. Comparar visitas, compras, ingreso y rentabilidad.
5.  Ampliar los datos: obtener la fecha de registro para analizar cohortes, e información de campañas y promociones.
