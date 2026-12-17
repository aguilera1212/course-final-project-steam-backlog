##  Steam: ¿tener un juego es lo mismo que jugarlo?

**Proyecto final — Data Analysis con Python**
Autores: Aguilera Nazareno y Garcia Antonella

## Rol elegido: Analista interno de una empresa presentando a su gerencia.

Somos analistas de datos de Steam y le presentamos a la gerencia si los usuarios realmente juegan los juegos que agregan a su biblioteca, y qué puede hacer la plataforma para que los usen más.

## Pregunta principal:

¿Qué relación existe entre la cantidad de usuarios que agregan un videojuego a su biblioteca de Steam y el uso que efectivamente le dan?

> Subpreguntas:
1. ¿Los juegos que más gente tiene son también los más jugados?
2. ¿Se juegan más los juegos gratis o los pagos?
3. ¿Los juegos más caros se juegan más?
4. ¿Las ofertas hacen que más gente juegue?


## Datasets:

> 1. Steam Games Dataset (dataset principal)

- Fuente: https://www.kaggle.com/datasets/fronkongames/steam-games-dataset
- Licencia: Steam Games Dataset (Fronkon Games, Kaggle): CC BY 4.0
- Qué representa: información de los juegos publicados en Steam, recolectada de la API de Steam y de SteamSpy.
- Registros:154.221 juegos.
- Período: datos actuales (versión descargada en diciembre de 2026).
- Variables principales usadas:

```
Name: Nombre del juego 
Estimated owners: Rango estimado de usuarios que tienen el juego (ej. "20000 - 50000")
Price: Precio en dólares (tienda de EE.UU.)
Median playtime forever: Minutos de juego del jugador típico (mediana)
Average playtime forever: Minutos de juego promedio
Peak CCU: Máximo de jugadores conectados a la vez
Genres: Géneros del juego
Release date: Fecha de lanzamiento
```

> 2. Steam Games Dataset: Player count history, Price history (dataset complementario)

- Fuente: https://data.mendeley.com/datasets/ycy3sy3vj2
- Licencia: Player count history, Price history (Wannigamage y otros, Mendeley Data): CC BY 4.0
- Qué representa: historial de precios y de jugadores conectados de 2.000 aplicaciones de Steam.
- Período: precios de abril de 2019 a agosto de 2020; jugadores de diciembre de 2017 a agosto de 2020.
- Archivos usados: solo usamos estos
  - `PriceHistory/`: un CSV por juego, con precio y descuento día por día.
  - `PlayerCountHistoryPart1/`: un CSV por juego, con jugadores conectados cada 5 minutos (los 1.000 juegos principales).
  - `applicationInformation.csv`: nombre de cada juego.

> Los dos datasets son de épocas distintas, por eso no se cruzan entre sí. Igual decidimos sumar el segundo para la subpregunta 4: como usuarios de Steam, vemos que todos los años se repite lo mismo (llegan las ofertas y aumentan los jugadores), y este fue el único dataset que encontramos para comprobarlo con números.
  

## Estructura del repositorio:

```
course-final-project-steam-backlog/

├── README.md                        
├── notebook.ipynb                   
├── .gitignore                       
├── data/
|    ├── applicationInformation.csv   
|    ├── games.csv                     
|    ├── PriceHistory/                
|    └── PlayerCountHistoryPart1/
└── visuals/
     ├── gratis_o_pagos.png
     ├── juegos_mas_influenciados_ofertas.png
     ├── mas_caro_es_mas_jugado.png
     ├── ofertas_influyen.png
     └── popular_igual_mas_jugado.png
```


## Cómo correr el notebook:

1. Clonar el repositorio:
   ```bash
   git clone [link del repo]
   cd course-final-project-steam-backlog
   ```

2. Instalar las librerías:
   ```bash
   pip install pandas matplotlib ipykernel
   ```

3. Descargar los datos (son pesados y no están en el repo):
   - `games.csv`: descargarlo desde [Kaggle](https://www.kaggle.com/datasets/fronkongames/steam-games-dataset) y guardarlo en `data/`.

   - `PriceHistory` y `PlayerCountHistoryPart1`: descargarlos desde [Mendeley Data](https://data.mendeley.com/datasets/ycy3sy3vj2), descomprimirlos y guardar las carpetas en `data/`.

4. Abrir `notebook.ipynb` en VS Code o Jupyter y apretar "Run All".

Advertencia:
La celda que analiza las ofertas recorre cientos de archivos y puede tardar unos minutos.


## Limpieza y preparación:

### Dataset principal
- Duenos: la columna `Estimated owners` viene como texto con un rango ("20000 - 50000"). Se separó en mínimo y máximo, y se calculó el punto medio para hacer cuentas. Para comparar se usaron los rangos agrupados en 4 categorías.
- Horas: los minutos de juego se pasaron a horas.
- Filtros:
  - Se eliminaron los juegos con 0 minutos de juego registrados (no tienen datos).
  - Se eliminaron los juegos con menos de 20.000 dueños (sus datos son poco confiables).
  - Un juego cuenta como jugado si el jugador típico lo jugó 2 horas o más. Usamos ese corte porque es el límite de Steam para pedir un reembolso: si se juega menos, se considera que lo probó y lo dejó.
- Gratis o pago: se creó una columna según si el precio es 0.
- Rangos de precio (solo juegos pagos): hasta USD 5, de 5 a 20, de 20 a 45 y más de 45. Se usó 45 como corte porque arriba de USD 60 había muy pocos juegos.
- Género: se tomó el primer género de cada juego.
- Fecha: se convirtió la fecha de lanzamiento a formato fecha y se extrajo el año.

Resultado: de 154.221 juegos quedaron 16.219 para el análisis: 14.298 pagos y 1.921 gratis.

### Dataset complementario:
- Los archivos de jugadores (cada 5 minutos) se pasaron a "promedio de jugadores por día".
- Se unieron con los precios del mismo día y se marcó cada día como "en oferta" (si tenía descuento) o "sin oferta".
- Se descartaron los juegos con menos de 7 días en oferta o sin oferta, porque no había suficientes días para comparar.
- El archivo de nombres tenía símbolos especiales (como ™) y se leyó con la codificación `latin-1`.

Resultado: 712 juegos analizados.


## KPIs:

Horas del jugador típico: Cuántas horas juega la persona típica que tiene el juego (mediana). Es la medida más directa del uso real. Se usa la mediana para que unos pocos jugadores muy intensivos no distorsionen el resultado. 

% de juegos jugados: Qué % de juegos se juega 2 horas o más. Separa los juegos que se usan de verdad de los que "se probaron y se dejaron". El corte de 2 horas es el límite que pone Steam para devolver un juego. 

% de uso por precio: ¿Los jugadores utilizan sus juegos dependiendo cuanto pagaron por el?

Aumento de jugadores en oferta: Cuánto % cambian los jugadores en los días de oferta frente a los días sin oferta. Mide si las ofertas generan uso, no solo ventas.

## KPIs descartados:
Índice de uso repartido (mediana ÷ promedio de horas): daba resultados poco creíbles (un 100% en los juegos pagos). En el 17% de los juegos la mediana y el promedio eran iguales, lo que distorsionaba el cálculo.

Jugadores activos cada 1.000 usuarios: daba valores tan bajos (0,006 y 0,02) que no permitían sacar conclusiones.

Precio de juego por hora: nos gusto el dato pero resulto irrelevante para el estudio


## Visualizaciones:

1. ¿Los juegos que más gente tiene se juegan más?: Barras, horas del jugador típico según la cantidad de usuarios.
2. ¿Se juegan más los juegos gratis o los pagos?: Barra apilada, % de juegos jugados y no jugados en cada grupo.
3. ¿Los juegos más caros se juegan más?: Barras horizontales, % de juegos jugados según el rango de precio.
4. Juegos que más jugadores sumaron estando en oferta: ranking de los 15 juegos con mayor aumento.
5. ¿Las ofertas hacen que más gente juegue?: Torta, % de juegos que suman jugadores en oferta.

## Hallazgos:

> 1. Solo los juegos gigantes se juegan mucho más
- Dato: los juegos con más de 10 millones de usuarios se juegan 15,3 horas; el resto, entre 3,5 y 5,4 horas.
- Interpretación: tener muchos usuarios no garantiza un uso alto. La diferencia aparece recién en los juegos más grandes, que suelen ser multijugador y se juegan durante años.
- Conclusión: el uso intenso se concentra en unos pocos juegos muy populares; la mayoría se juega poco aunque la tenga mucha gente.

> 2. Los juegos pagos se juegan más que los gratis
- Dato: el jugador típico juega casi 4 horas un juego pago y solo 1,6 horas uno gratis. [Agregar el % de jugados de cada grupo.]
- Interpretación: agregar un juego gratis a la biblioteca no cuesta nada, así que muchos se agregan "por las dudas" y quedan olvidados.
- Conclusión: haber pagado por un juego genera un compromiso mayor con usarlo.

> 3. Cuanto más caro, más se juega, hasta los USD 20
- Dato: el 72% de los juegos de hasta USD 5 se juega 2 horas o más, frente al 94% de los de más de USD 20. Entre USD 20 a 45 y más de USD 45 casi no hay diferencia (94,24% contra 94,37%).
- Interpretación: quien paga más por un juego tiende a aprovecharlo, pero a partir de cierto precio el efecto se estanca.
- Conclusión: subir el precio por encima de USD 20 no hace que el juego se use más.

> 4. Las ofertas hacen que más gente juegue
- Dato: en el 91% de los 712 juegos analizados aumentan los jugadores durante las ofertas. En un juego típico, el aumento es del 28%.
- Interpretación: las ofertas no solo generan ventas: también traen jugadores de vuelta o atraen nuevos.
- Conclusión: las ofertas son una herramienta efectiva para aumentar el uso de un juego.

> 5. Las ofertas impactan más en los juegos chicos
- Dato: el juego que más jugadores sumó fue Star Merc (+3.046%), y los 15 primeros del ranking superan el +243%. Son casi todos juegos chicos.
- Interpretación: en juegos con pocos jugadores, una oferta les da una visibilidad que no tienen el resto del año.
- Conclusión: para los juegos chicos, las ofertas pueden ser la principal forma de conseguir jugadores. (Ojo: en juegos con muy pocos jugadores, los porcentajes se ven enormes aunque sean pocas personas.)

## Conclusiones y recomendaciones:

> Respuesta a la pregunta principal:
Hay relación, pero no es directa. Los juegos con más usuarios se juegan más, pero la diferencia fuerte aparece solo en los gigantes. Lo que más influye en el uso es "haber pagado" por el juego, y las "ofertas" hacen que más gente vuelva a jugar.

## Recomendaciones para un estudio o publisher:

1. No medir el éxito solo por la cantidad de usuarios: Un juego puede estar en millones de bibliotecas y jugarse poco. Hay que medir también cuánto se juega.
2. En juegos gratis, el desafío es que la gente los juegue, no que los agregue. Conviene enfocarse en las primeras horas de juego, que es donde se pierde a la mayoría.
3. Un precio de hasta USD 20 alcanza para lograr compromiso. Subirlo más no aumenta el uso.
4. Usar las ofertas como herramienta para atraer jugadores, sobre todo en juegos chicos o poco conocidos.

## Supuestos y limitaciones:

> Supuestos:
- Para los cálculos se usó el*punto medio del rango de dueños (por ejemplo, 35.000 para "20000 - 50000").
- Un juego cuenta como "jugado" si el jugador típico lo jugó 2 horas o más.
- "Dueño" incluye a quienes agregaron un juego gratis a su biblioteca, no solo a quienes lo compraron.
- Se tomó solo el primer género de cada juego.

> Limitaciones
- Los dueños son estimaciones en rangos, no cifras reales: Steam no publica sus ventas.
- No hay datos por usuario: no se puede saber qué hace cada persona con su biblioteca, solo cómo se comporta cada juego en general.
- Los precios son los de la tienda de EE.UU., en dólares y al momento de recolectar los datos, no los que pagó cada usuario.
- Los datos de ofertas son de 2019–2020, una época distinta a la del dataset principal. 
- Las grandes ofertas de Steam caen en vacaciones y fin de año, cuando la gente ya juega más. Eso puede inflar el aumento atribuido a las ofertas.
- En juegos chicos, los porcentajes de aumento se ven muy grandes aunque representen pocas personas.

## Próximos análisis:
- ¿Cuántos nuevos dueños gana un juego en una oferta? Haría falta un historial de ventas, que Steam no publica.
- Datos por usuario más recientes, para medir cuántos juegos de cada biblioteca nunca se abren. El único dataset público con esa información es de 2017.
- ¿Influyen las reseñas o el modo multijugador en el uso? Se podría analizar con columnas que ya tiene el dataset principal.

## Herramientas:
- Python
- Pandas
- Matplotlib
- Jupyter Notebook (VS Code)
- Git y GitHub

## Fuentes:
- Fronkon Games. "Steam Games Dataset" Kaggle. https://www.kaggle.com/datasets/fronkongames/steam-games-dataset
- Wannigamage, D., Barlow, M., Lakshika, E. y Kasmarik, K. (2020). "Steam Games Dataset: Player count history, Price history and data about games" Mendeley Data. https://data.mendeley.com/datasets/ycy3sy3vj2