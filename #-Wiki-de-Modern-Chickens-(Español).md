# Wiki de Modern Chickens (Español)

[Inicio](https://github.com/Modern-Mods/ModernChickens/wiki) | [English](https://github.com/Modern-Mods/ModernChickens/wiki/%23-Modern-Chickens-Wiki-(English)) | **Español**

Modern Chickens es un port a **NeoForge 1.21.1** de los clásicos **Chickens** y **Roost**. Recupera el ciclo de automatización de recursos basado en la cría: un gran catálogo de pollos, árboles de cría configurables, Roosts automáticos, huevos de fluidos y químicos, generación de energía con pollos y radiación opcional de Mekanism.

## Descargas

+ [CurseForge](https://www.curseforge.com/minecraft/mc-mods/modern-chickens)
+ [Modrinth](https://modrinth.com/mod/modern-chickens)
+ [Versiones en GitHub](https://github.com/Modern-Mods/ModernChickens/releases)

## Índice

1. [Primeros pasos](#primeros-pasos)
2. [Pollos y cría](#pollos-y-cría)
3. [Variantes de madera y el Breeze Chicken](#variantes-de-madera-y-el-breeze-chicken)
4. [Roosts, Henhouses y Nests](#roosts-henhouses-y-nests)
5. [Máquinas aviares](#máquinas-aviares)
6. [Mega Chickens](#mega-chickens)
7. [Pollos radiactivos](#pollos-radiactivos)
8. [Pollos Void Miner](#pollos-void-miner)
9. [Mods integrados](#mods-integrados)
10. [Pollos personalizados](#pollos-personalizados)
11. [Configuración](#configuración)
12. [Soporte de KubeJS](#soporte-de-kubejs)
13. [Ingrediente Variant](#ingrediente-variant)

***

## Primeros pasos

Modern Chickens gira en torno a un solo ciclo: **recolectar, analizar, criar, automatizar y escalar**. Esta sección explica cada paso y lista lo que necesitas para usar el mod.

### Requisitos

| Requisito | Estado |
| --- | --- |
| Minecraft 1.21.1 | Obligatorio |
| NeoForge 21.1.x | Obligatorio |
| Patchouli | Obligatorio. El mod incluye una guía dentro del juego (ver abajo). |
| Mekanism | Opcional. Hace falta para los pollos químicos y de gas de Mekanism, el Avian Chemical Converter y el puente de radiación. |
| JEI | Opcional. Añade categorías de recetas de cría, estadísticas, convertidores y rociado. |
| Jade o WTHIT | Opcional. Añade información en pantalla sobre pollos, máquinas, tanques, energía y progreso. |
| KubeJS | Opcional. Ver [Soporte de KubeJS](#soporte-de-kubejs). |

Los pollos propios de otros mods solo se registran cuando el mod (o el recurso que producen) existe, así que el juego base de cría y Roosts nunca necesita todas las integraciones. Ver [Mods integrados](#mods-integrados).

La **guía** del juego es un libro de Patchouli disponible en la pestaña creativa de Modern Chickens. Cubre todos los bloques, máquinas y objetos.

### El ciclo de juego

#### 1. Recolectar

Consigue tus primeros pollos con las apariciones naturales, los huevos de aparición y el catálogo de Tier 1. Lanza huevos de colores para obtener variantes teñidas. El Chicken Catcher convierte un pollo adulto en un **Chicken Item**, que es la forma que aceptan todas las máquinas.

#### 2. Analizar

Haz clic derecho sobre un pollo con el **Analyzer** para revelar sus estadísticas ocultas: **Growth**, **Gain** y **Strength**. Ver [Pollos y cría](#pollos-y-cría).

#### 3. Criar

Pon dos pollos y semillas en el **Chicken Breeder**. Cruzar a los padres correctos desbloquea tiers superiores, y criar dos aves de la misma raza sube sus estadísticas hacia 10.

#### 4. Automatizar

Pon pollos en un **Roost** y deja que un **Collector**, tolvas o tuberías de objetos lleven sus drops a un almacén. Un **Henhouse** recoge los drops de los pollos que andan cerca. Ver [Roosts y Henhouses](#roosts-henhouses-y-nests).

#### 5. Escalar

Añade **Nests** y **Roosters** para obtener bonificaciones de producción, la **Incubator** para convertir huevos de aparición en Chicken Items, y las máquinas aviares para abrir huevos de fluidos, químicos y de flux y para crear pollos nuevos con el rociado. Ver [Máquinas aviares](#máquinas-aviares).

Después ajusta tu pack: `config/chickens.toml` guarda las opciones globales (ver [Configuración](#configuración)) y `config/custom_chickens.toml` guarda las tablas de cada pollo, su ritmo de puesta, drops, padres y reglas de aparición (ver [Pollos personalizados](#pollos-personalizados)).

![Chickens available in ATM10](https://i.imgur.com/YxIPuRC.gif)

### Conviene saber

+ El catálogo, los drops, los padres, los tipos de aparición, las texturas y los coeficientes de puesta están basados en datos. El catálogo exacto depende de los mods de tu instancia.
+ Los pollos de tier alto normalmente no aparecen de forma natural, así que la cría es la progresión prevista.
+ JEI y el Analyzer son las referencias fiables dentro del juego para saber qué existe en tu instancia.
+ Los archivos de configuración no se recargan en caliente. Cierra el juego, edita el archivo y reinícialo.

### Nombres en español dentro del juego

Esta wiki usa los nombres originales en inglés de los bloques y objetos, porque la traducción al español del mod es parcial. Estos son los nombres que muestra el archivo `es_es` para los que sí están traducidos:

| Nombre en esta wiki | Nombre en el juego (`es_es`) |
| --- | --- |
| Roost | Gallinero |
| Henhouse | Gallinero |
| Nest | Nido |
| Chicken Breeder | Criador de Pollos |
| Roost Collector | Colector de Gallinero |
| Incubator | Incubadora |
| Chicken Analyzer | Analizador de Pollos |
| Chicken Catcher | Capturador de Pollos |
| Avian Fluid Converter | Convertidor de Fluidos Aviar |
| Avian Chemical Converter | Convertidor Químico Aviar |
| Avian Flux Converter | Convertidor de Flux Aviar |
| Avian Dousing Machine | Máquina de Rociado Aviar |
| Rooster | Gallo |

En `es_es` el Roost y el Henhouse comparten el mismo nombre, "Gallinero". Los demás bloques y objetos se muestran en inglés.

### Siguientes pasos

+ [Pollos y cría](#pollos-y-cría) - estadísticas, tiers, apariciones y comandos
+ [Roosts y Henhouses](#roosts-henhouses-y-nests) - bloques de producción
+ [Máquinas aviares](#máquinas-aviares) - convertidores, rociado y energía
+ [Mods integrados](#mods-integrados) - qué mods desbloquean qué pollos

***

## Pollos y cría

Esta sección cubre las estadísticas de los pollos, el Analyzer y el Breeder, los tiers, los huevos de colores, la aparición natural (incluida la regla de aparición de cada pollo básico), los datapacks de planes de aparición y los comandos.

### Chicken Items y el Catcher

Cada raza puede existir como criatura y como objeto. Un **Chicken Item** recuerda la raza, las estadísticas Growth, Gain y Strength y si el ave es un gallo. Las máquinas solo aceptan pollos en forma de objeto.

+ El **Chicken Catcher** convierte un pollo adulto en un Chicken Item con un clic derecho y conserva sus estadísticas exactamente. Las crías no se pueden capturar. El Catcher normal tiene durabilidad limitada y se rompe al agotarse.
+ El **Creative Catcher** nunca se desgasta y solo está disponible en modo creativo.
+ Haz clic derecho sobre un pollo vanilla con un Libro para convertirlo en un **Smart Chicken**, la plantilla en blanco que usa la [Avian Dousing Machine](#máquinas-aviares).
+ Los Chicken Items se pueden volver a colocar en el mundo o meter en un Roost o un Breeder. La [Incubator](#incubator) convierte huevos de aparición en Chicken Items.

### Estadísticas: Growth, Gain y Strength

Cada estadística va de 1 a 10. Un pollo recién aparecido o incubado es 1/1/1.

| Estadística | Qué hace |
| --- | --- |
| **Growth** | Acelera la producción. En un Roost acorta el tiempo entre drops. Un pollo en el mundo también crece y pone huevos más rápido con Growth alto. |
| **Gain** | Aumenta cuántos objetos produce el pollo en cada drop (ver la tabla de abajo) cuando `general.scalingDrops` está activado. |
| **Strength** | Decide cuánto pesa cada padre al transmitir estadísticas a la descendencia. Un padre con más Strength influye más en la cría. |

Con `scalingDrops` activado (el valor por defecto), Gain controla el tamaño de la pila de cada drop:

| Gain | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Objetos por drop | 1 | 3 | 6 | 10 | 16 | 23 | 31 | 41 | 52 | 64 |

Algunos pollos ignoran Gain y ponen siempre una cantidad fija (por ejemplo los [Pollos Void Miner](#pollos-void-miner)). Los Flux Eggs también dependen de las tres estadísticas, ver [Máquinas aviares](#convertidor-de-flux-y-generación-de-redstone-flux).

### El Analyzer

Haz clic derecho sobre un pollo con el **Chicken Analyzer** para revelar sus estadísticas. Mientras un pollo no está analizado, sus estadísticas siguen ocultas en los tooltips. Analizar es permanente y no tiene efectos secundarios, así que analiza todas las aves que pienses criar.

### Cría

#### El Chicken Breeder

El **Chicken Breeder** tiene dos ranuras de pollo, una ranura de semillas y dos ranuras de mejoras.

1. Pon dos Chicken Items que no sean gallos en las dos ranuras de pollo.
2. Añade semillas. Cada ciclo de cría consume 2 semillas.
3. Espera. Los ciclos son más rápidos con padres de tier alto (unos 3 segundos en tier 1, 2 segundos en tier 2 y 1 segundo desde tier 3), y después se escalan con `general.breederSpeed` y los Speed Upgrades.
4. La cría se entrega como Chicken Item. Si la salida está llena, el ciclo se salta y no cae nada al suelo.

Qué obtienes:

+ Cruzar dos razas **distintas** puede dar cualquiera de los padres o, con suerte, el hijo de tier superior que desbloquea la pareja. Cuanto mayor es el tier del hijo, menor es la probabilidad.
+ Cruzar dos pollos de la **misma** raza te da esa raza otra vez con mejores estadísticas. El hijo toma la media de los padres ponderada por Strength más una bonificación aleatoria de 1 o 2 por estadística, con tope en 10. Así llevas una línea hacia 10/10/10.

También puedes criar pollos en el mundo dándoles semillas. Un **Rooster** cargado puede provocar la cría por ti, ver [Roosts, Henhouses y Nests](#roosts-henhouses-y-nests). Con un gallo, la gallina decide el tipo y la genética de la cría.

#### Tiers

Cada raza tiene un tier. Por defecto es el tier más alto de los padres más uno, y tier 1 cuando no tiene padres (un pack puede fijarlo, ver [Pollos personalizados](#pollos-personalizados)).

+ Las razas de tier 1 aparecen en el mundo. Los tiers superiores se consiguen criando dos padres concretos.
+ Cuanto mayor es el tier, menor es la probabilidad de que un intento de cría tenga éxito.
+ El tiempo mínimo entre drops crece con el tier: `6000 x tier x layCoefficient` ticks.
+ Muchas razas solo existen si está instalado el mod que aporta su drop. Si no se encuentra el objeto de salida al cargar, la raza se desactiva y sus hijos quedan pendientes. Por eso la lista de razas crece al añadir mods.

JEI muestra las recetas de cría de cada pollo, y `/chickens export breeding` escribe todo el grafo de cría en un archivo (ver [Comandos](#comandos)).

### Huevos de colores

Los Coloured Eggs son huevos arrojadizos. Lanza uno para que nazca una variante teñida de pollo, y a veces más de una cría.

### Aparición natural

Modern Chickens no usa un sistema de población aparte. Añade sus aves a la lista normal de apariciones `CREATURE` y respeta el límite de mobs compartido.

+ Las aves modernas se añaden a los biomas que ya tienen aparición de pollo vanilla. Las entradas del pollo vanilla no se tocan, por compatibilidad con mods de biomas.
+ Las camadas por defecto son de 1 a 2 aves. Los gallos aparecen solos y con poco peso.
+ Solo aparecen de forma natural las razas de tier 1 con un tipo de aparición distinto de `NONE`, salvo que un pollo tenga `allowNaturalSpawn` activado. Las razas con padres son solo de cría por defecto.
+ El peso de Modern Chickens en un bioma sigue `general.spawnProbability` (10 por defecto, igual que el pollo vanilla). Dentro de la lista, los tiers bajos son más comunes que los altos, y un peso de aparición por pollo puede cambiarlo (`spawnWeight` en KubeJS, ver [Soporte de KubeJS](#soporte-de-kubejs)).
+ Los biomas nevados usan el 75 % del peso base y el End el 50 %. El peso en el Nether se escala con `general.netherSpawnChanceMultiplier`.
+ Los Mega Chickens tienen su propia regla rara, ver [Mega Chickens](#mega-chickens).

#### Tipos de aparición

| Tipo de aparición | Dónde |
| --- | --- |
| `NORMAL` | Biomas del Overworld que no son nevados |
| `SNOW` | Biomas con la etiqueta `#c:is_snowy` |
| `HELL` | El Nether (además hace al pollo inmune al fuego) |
| `END` | El End |
| `NONE` | Nunca aparece de forma natural |

#### Reglas de aparición por pollo

Algunos pollos básicos solo aparecen donde tiene sentido, incluso en biomas sin pollos vanilla:

| Pollo | Dónde aparece |
| --- | --- |
| Sand Chicken | Playas y desiertos |
| Snowball Chicken | Biomas helados con hielo o nieve |
| White, Log y Flint | Cualquier bioma terrestre del Overworld salvo desiertos, playas, océanos e islas de champiñones |
| Quartz Chicken | Todos los biomas del Nether, fortalezas incluidas |
| Soul Sand Chicken | Valles de Arena de Almas y fortalezas del Nether |
| Ender Chicken | El End, ciudades del End incluidas |

El Ice Chicken no aparece de forma natural: se consigue criándolo. Todos los demás pollos siguen su propio tipo de aparición de la tabla anterior.

### Datapacks de planes de aparición

Puedes ajustar cada tipo de aparición sin tocar la configuración. Coloca archivos JSON en:

```text
data/<namespace>/chickens/spawn_plans/
```

Cada archivo sobrescribe un tipo de aparición. Al recargar los datapacks (o reiniciar el servidor) se vuelven a aplicar, y si quitas el archivo se restauran los valores por defecto. Si dos archivos apuntan al mismo tipo de aparición, se registra un aviso y gana el último.

| Campo | Tipo | Comportamiento |
| --- | --- | --- |
| `spawn_type` | Texto, obligatorio | `normal`, `snow`, `end` o `hell`. Elige a qué grupo de biomas se aplica el archivo. |
| `spawn_weight` | Entero | Peso absoluto de ese grupo. Si se omite, se usa el peso derivado de `chickens.toml`. |
| `weight_multiplier` | Número | Multiplica el peso configurado en lugar de reemplazarlo. No se puede combinar con `spawn_weight`. |
| `min_brood_size` | Entero | Tamaño mínimo del grupo. |
| `max_brood_size` | Entero | Tamaño máximo del grupo. Si es menor que el mínimo, se sube al mínimo. |
| `spawn_charge` | Número | Carga de mob usada por los ajustes de aparición del bioma (vanilla la usa para limitar la densidad). |
| `energy_budget` | Número | Presupuesto de energía de aparición que se usa junto con la carga de mob. |

Todos los números deben ser mayores que cero; si no, el archivo se ignora con un aviso. El tamaño de camada siempre tiene tope en 2.

Ejemplo: más pollos en el Overworld, en grupos de dos como máximo:

```json
{
  "spawn_type": "normal",
  "weight_multiplier": 1.5,
  "min_brood_size": 1,
  "max_brood_size": 2
}
```

Las claves antiguas `overworldSpawnChance`, `netherSpawnChance` y `endSpawnChance` se siguen leyendo para que las configuraciones viejas funcionen, pero ya no fuerzan apariciones junto a los jugadores.

### Comandos

Todos los comandos `/chickens` requieren nivel de permiso 4 (operador).

```text
/chickens spawn multiplier <value>
/chickens spawn debug <true|false>
/chickens spawn summon <chickenNameOrId>
/chickens spawn summon_random [normal|snow|end|hell]
/chickens givechickenitem <chicken> <growth> <gain> <strength> <amount>
/chickens custom list
/chickens export breeding
/chickens kill
```

| Comando | Qué hace |
| --- | --- |
| `spawn multiplier <value>` | Multiplica el peso de aparición de todos los biomas (de 0 a 1000). Vuelve a ponerlo en `1` para restaurar los valores por defecto. |
| `spawn debug <true\|false>` | Informa en el chat de cada aparición natural de pollo, con su raza y coordenadas. |
| `spawn summon <chickenNameOrId>` | Hace aparecer esa raza a tu lado. Acepta el id numérico, el nombre de entidad o el nombre visible. |
| `spawn summon_random [type]` | Hace aparecer un pollo aleatorio del grupo de ese tipo de aparición (`normal` por defecto). |
| `givechickenitem` | Entrega Chicken Items con las estadísticas que elijas (de 1 a 10 cada una, cantidad de 1 a 16). |
| `custom list` | Lista los pollos personalizados cargados. |
| `export breeding` | Escribe el grafo de cría en `logs/chickens.gml`, dentro de la carpeta del juego. |
| `kill` | Elimina todos los pollos de Modern Chickens de la dimensión actual, sin drops. |

***

## Variantes de madera y el Breeze Chicken

Algunos pollos tienen una variante por cada madera. Cada variante pone su propio objeto, no aparece de forma natural (se consigue criándola) y tiene su propia textura de entidad e icono de inventario, con el mismo diseño que el pollo base.

### Pollos de troncos

Todos se crían con el **Log Chicken** y un pollo de tinte que combine con la madera.

| Pollo | Pone | Segundo padre |
| --- | --- | --- |
| Spruce Log Chicken | Tronco de Abeto | Brown Chicken |
| Birch Log Chicken | Tronco de Abedul | White Chicken |
| Jungle Log Chicken | Tronco de Jungla | Brown Chicken |
| Acacia Log Chicken | Tronco de Acacia | Red Chicken |
| Dark Oak Log Chicken | Tronco de Roble Oscuro | Black Chicken |
| Mangrove Log Chicken | Tronco de Manglar | Red Chicken |
| Cherry Log Chicken | Tronco de Cerezo | Pink Chicken |
| Bamboo Block Chicken | Bloque de Bambú | Green Chicken |
| Crimson Stem Chicken | Tallo Carmesí | Purple Chicken |
| Warped Stem Chicken | Tallo Distorsionado | Green Chicken |
| Pale Oak Log Chicken (solo Minecraft 26.1.2) | Tronco de Roble Pálido | Gray Chicken |

### Pollos de puertas

El **Door Chicken** pone una Puerta de Roble. Hay uno más por cada otra madera, y cada uno pone la puerta de su propia madera. En Minecraft 1.21.1 y 26.1.2 se crían con el Door Chicken y el pollo de troncos de la misma madera:

| Pollo | Pone | Segundo padre |
| --- | --- | --- |
| Spruce Door Chicken | Puerta de Abeto | Spruce Log Chicken |
| Birch Door Chicken | Puerta de Abedul | Birch Log Chicken |
| Jungle Door Chicken | Puerta de Jungla | Jungle Log Chicken |
| Acacia Door Chicken | Puerta de Acacia | Acacia Log Chicken |
| Dark Oak Door Chicken | Puerta de Roble Oscuro | Dark Oak Log Chicken |
| Mangrove Door Chicken | Puerta de Manglar | Mangrove Log Chicken |
| Cherry Door Chicken | Puerta de Cerezo | Cherry Log Chicken |
| Bamboo Door Chicken | Puerta de Bambú | Bamboo Block Chicken |
| Crimson Door Chicken | Puerta Carmesí | Crimson Stem Chicken |
| Warped Door Chicken | Puerta Distorsionada | Warped Stem Chicken |
| Pale Oak Door Chicken (solo Minecraft 26.1.2) | Puerta de Roble Pálido | Pale Oak Log Chicken |

En Minecraft 1.20.1 no hay pollos de troncos de madera aparte del de Cerezo, así que el segundo padre es un pollo de un color parecido: Log Chicken (Abeto), White Chicken (Abedul), Green Chicken (Jungla), Orange Chicken (Acacia), Brown Chicken (Roble Oscuro), Red Chicken (Manglar), Cherry Log Chicken (Cerezo), Lime Chicken (Bambú), Netherwart Chicken (Carmesí) y Cyan Chicken (Distorsionado).

### Otras razas nuevas

| Pollo | Pone | Padres | Versiones |
| --- | --- | --- | --- |
| Breeze Chicken | Vara de Breeze | Snowball Chicken + Ender Chicken (White Chicken + Ender Chicken en 26.1.2) | 1.21.1 y 26.1.2 |
| Resin Brick Chicken | Ladrillo de Resina | Clay Chicken + Orange Chicken | Solo 26.1.2 |

***

## Roosts, Henhouses y Nests

La parte de producción del mod: bloques que guardan pollos y recogen lo que ponen, y los Roosters, Nests e Incubator que lo aceleran todo.

### Roost

El **Roost** es la base de cualquier granja de pollos. Mete Chicken Items dentro y producirá periódicamente sus drops en sus ranuras de salida internas. Sin comida, sin IA de criaturas y sin lag.

+ **Pollos:** una ranura que admite una pila de hasta 16 Chicken Items de la misma raza y estadísticas.
+ **Salida:** cuatro ranuras de salida que se llenan con el tiempo. El ritmo de producción depende de Growth, Gain y Strength de las aves y de cuántas comparten el Roost.
+ **Mejoras:** dos ranuras de mejoras, para Speed Upgrades (cada una suma un 20 % de velocidad, hasta 5) y Stack Upgrades (hasta 4).
+ **Bonificaciones:** el aura de un Nest o Mechanical Nest cercano, y las mejoras. Todas se acumulan.

La velocidad global de producción se controla con `general.roostSpeed`.

### Roost Collector

El **Roost Collector** recoge la producción terminada de los Roosts y Mechanical Roosts cercanos y la guarda en su propio almacén, para que no tengas que vaciar los Roosts a mano. Después, tolvas o tuberías de objetos pueden sacar los objetos de él.

+ Su rango de búsqueda es `general.collectorScanRange` (4 por defecto).
+ Una Range Upgrade amplía el área que atiende (hasta 4 mejoras).

### Henhouse

El **Henhouse** recoge los drops de los pollos vivos que andan cerca y los guarda en su inventario. Es útil para Huevos de Dragón, Estrellas del Nether y otros drops que quieres sin meter los pollos en un Roost.

+ Funciona con **balas de heno** o con FE/RF de cualquier fuente de energía estándar. Una unidad de carga recoge un objeto. Una bala de heno aporta 100 unidades y el heno gastado se convierte en tierra.
+ Los drops caen en un inventario de salida de 3x3 que tolvas o tuberías pueden vaciar por debajo.
+ Existe en todos los tipos de madera: Oak, Spruce, Birch, Jungle, Acacia, Dark Oak, Mangrove, Cherry, Bamboo, Crimson y Warped, más Pale Oak en Minecraft 26.1.2. La receta es la misma para todos, con los tablones correspondientes.

### Rooster

![Rooster](https://i.imgur.com/d49iLC3.png)

Los Roosters son aves de utilidad inspiradas en el mod Hatchery. Nunca ponen huevos; su trabajo es apoyar la cría y la producción de los Roosts.

+ **IA de pollo normal:** deambulan, siguen la comida de pollo, entran en pánico y buscan gallinas adultas cercanas.
+ **Carga de semillas:** haz clic derecho sobre un gallo con la mano vacía o con comida de pollo para abrir su pequeño inventario. Se aceptan los objetos de `#minecraft:chicken_food`. Cada par de semillas se convierte en dos puntos de carga de semillas.
+ **Fecundación:** un gallo adulto cargado busca un pollo adulto cercano que no sea gallo, gasta dos puntos de carga y provoca la cría. La gallina decide el tipo y la genética de la cría, así que las gallinas personalizadas conservan su linaje y estadísticas.
+ **Forma de objeto:** el Chicken Catcher convierte a un gallo maduro en un Chicken Item marcado como gallo. Se puede volver a colocar en el mundo o meter en un Nest.
+ **Sinergia con el Roost:** los Roosts buscan Nests activos dentro del rango del aura de gallos. Los gallos de un Nest activo suman una bonificación de producción sobre la velocidad base del Roost.

| Clave | Por defecto | Descripción |
| --- | ---: | --- |
| `general.roosterAuraMultiplier` | `1.25` | Multiplicador de producción del Roost con un gallo activo. Cada gallo extra suma la misma bonificación, así que `1.25` con tres gallos es `1 + 3 x 0.25 = 1.75` veces el ritmo base. Un valor de `1.0` o menos desactiva la bonificación. |
| `general.roosterAuraRange` | `4` | Radio horizontal, en bloques, en el que los Roosts buscan Nests activos. `0` desactiva el aura. |
| `general.roostSpeed` | `1.0` | Multiplicador global de velocidad del Roost, aplicado antes del aura. |

### Nest

![Nest](https://i.imgur.com/0Pqh6ng.png)

El **Nest** convierte gallos capturados y semillas en un aura que potencia los Roosts cercanos. Por sí mismo no produce objetos.

+ **Dos ranuras:** una ranura de semillas a la izquierda y una de gallo a la derecha.
+ **Semillas:** la ranura de semillas acepta la etiqueta de objetos `chickens:nest_seeds`, que por defecto contiene semillas de trigo, remolacha, sandía y calabaza. Los packs pueden ampliarla, ver [Soporte de KubeJS](#soporte-de-kubejs).
+ **Ranura de gallo:** solo acepta Chicken Items marcados como gallo. Los Chicken Items normales van en Roosts o Breeders.
+ **Automatización:** el Nest ofrece acceso por caras a tolvas y tuberías de objetos.
+ **Combustible del aura:** cuando hay al menos un gallo, el Nest consume una semilla cada vez y la convierte en tiempo de aura. Se pausa si no hay gallo. Cuando se acaban las semillas, el aura se apaga.
+ **Tope de gallos:** solo cuenta para el aura el número de gallos configurado. Los gallos de más no la hacen más fuerte.

| Clave | Por defecto | Descripción |
| --- | ---: | --- |
| `general.nestMaxRoosters` | `1` | Máximo de gallos que cuenta un Nest (se limita a 1-16). |
| `general.nestSeedDurationTicks` | `1200` | Tiempo de aura de una semilla en ticks; 1200 son 60 segundos. `0` desactiva la producción de aura. |

### Incubator

![Incubator](https://i.imgur.com/5pxcUQB.png)

![Incubator GUI](https://i.imgur.com/a7w4Cdl.png)

La **Incubator** es una máquina alimentada con RF que convierte los huevos de aparición de Modern Chickens en Chicken Items portátiles con estadísticas 1/1/1 por defecto. Los objetos pueden ir a Roosts o Breeders, o volver al mundo como entidades. Es el puente habitual entre la Avian Dousing Machine y tu línea de producción.

+ **Entrada:** la ranura izquierda acepta huevos de aparición de Modern Chickens.
+ **Salida:** la ranura derecha produce el Chicken Item correspondiente.
+ **Energía:** toma RF de los bloques adyacentes mediante la capability de energía de NeoForge y muestra la energía almacenada en su interfaz.
+ **Proceso:** cada operación usa por defecto una barra de progreso de 200 ticks y va reservando el coste de RF configurado a medida que avanza.
+ **Automatización:** los huevos entran por arriba o por los lados, y los Chicken Items salen por abajo.

| Clave | Por defecto | Descripción |
| --- | ---: | --- |
| `general.incubatorEnergyCost` | `10000` | Coste de RF por Chicken Item (mínimo 1). |
| `general.incubatorCapacity` | `100000` | Capacidad interna de RF. |
| `general.incubatorMaxReceive` | `4000` | RF máximo recibido por tick de los bloques adyacentes. |

### Mechanical Roost, Mechanical Nest y mejoras

Son las versiones con energía, pensadas para el tramo final de la partida. Sus valores están en [Configuración](#configuración).

+ **Mechanical Roost:** un Roost con RF y cuatro filas de pollos independientes, cada una con su propio almacén de salida, de modo que cuatro razas distintas funcionan en un mismo bloque sin mezclar sus drops.
+ **Mechanical Nest:** funciona con RF y un **Robot Rooster** en lugar de semillas. Mantiene un aura que potencia los Roosts y Mechanical Roosts cercanos mientras tenga energía. Su rango es fijo (`general.mechanicalNestRange`, 5 por defecto) y las Range Upgrades no le afectan.
+ **Robot Chickens y Robot Roosters:** dale mejoras de máquina compatibles a un Smart Chicken para convertirlo en un Robot Chicken (necesita una cantidad aleatoria de entre 8 y 48 mejoras). Junta un Robot Chicken con un Rooster en el Overworld para iniciar una conversión de dos minutos a Robot Rooster.
+ **Módulos de mejora:** Speed acorta el ciclo de producción, Stack da más producción por ciclo, Storage Capacity amplía el búfer interno, Range amplía lo que atiende un Collector o Nest, y RF aumenta la capacidad y el rendimiento de energía.
+ **Machine Configurator:** haz clic derecho sobre la cara de una máquina para cambiar su modo de objetos, fluidos, químicos y energía entre Disabled, Input, Output e Input/Output. Con clic derecho agachado retrocedes por los modos.

***

## Máquinas aviares

Las máquinas aviares convierten huevos en fluidos, químicos y energía, y convierten reactivos en pollos nuevos. La cadena completa es:

**Pollo de recurso -> huevo líquido, químico o de gas -> búfer del convertidor -> tuberías, tanques o máquinas**

### Huevos dinámicos

Al arrancar, Modern Chickens crea un huevo líquido para los fluidos registrados que tienen cubo, y un huevo químico o de gas para cada químico o gas de Mekanism. Los huevos generados toman el nombre y el color de su recurso. Los pollos que ponen estos huevos existen cuando el mod, `custom_chickens.toml` o un script de KubeJS los define, así que un fluido nuevo siempre recibe su huevo, pero el pollo correspondiente solo está si alguien lo define.

Los huevos líquidos, químicos y de gas se pueden desactivar con `general.enableFluidChickens`, `general.enableChemicalChickens` y `general.enableGasChickens`.

![Dynamic fluid eggs](https://i.imgur.com/37OGGEr.png)

![Dynamic chemical eggs](https://i.imgur.com/jG71Xpp.png)

### Fluid Converter y Chemical Converter

![Avian Fluid and Chemical Converters](https://i.imgur.com/kokLuyI.jpeg)

Los huevos líquidos y químicos ya no hay que colocarlos a mano. Mete un huevo líquido en el **Avian Fluid Converter**, o un huevo químico o de gas en el **Avian Chemical Converter** (necesita Mekanism). El convertidor rompe la cáscara, guarda el contenido en un búfer interno y alimenta cada tick a los tanques, tuberías, tubos o máquinas adyacentes. El fluido o químico que obtienes depende de la raza que puso el huevo.

+ **JEI:** lista todos los huevos compatibles y el volumen que producen. El bloque del convertidor es un catalizador de JEI.
+ **Monitorización:** Jade y WTHIT muestran el nombre del recurso, la cantidad almacenada y la capacidad sin abrir la interfaz.
+ **Automatización:** combínalo con el transporte normal de fluidos o químicos para sacar experiencia, biocombustible, residuos radiactivos y otros recursos directamente del gallinero.

| Clave | Por defecto | Descripción |
| --- | ---: | --- |
| `general.avianFluidConverterCapacity` | `8000` | Búfer de fluido en mB. |
| `general.avianFluidConverterTransferRate` | `2000` | Transferencia de fluido en mB por tick. |
| `general.avianChemicalConverterCapacity` | `8000` | Búfer de químicos. |
| `general.avianChemicalConverterTransferRate` | `2000` | Transferencia de químicos por tick. |
| `general.liquidEggHazardsEnabled` | `true` | Tooltips de peligro y efectos al colocar huevos peligrosos. |

### Dousing Machine

![Converting chemicals](https://i.imgur.com/fwZnEtI.jpeg)

![Converting liquids](https://i.imgur.com/Ge7zx4b.jpeg)

La **Avian Dousing Machine** crea pollos nuevos. Consume un pollo, un reactivo almacenado y RF, y produce el huevo de aparición del pollo correspondiente, así que puedes desbloquear razas en supervivencia sin comandos ni ediciones manuales del registro.

+ **Entrada:** pon un huevo de aparición de Smart Chicken o un Smart Chicken capturado en la ranura de entrada. La vía automática solo acepta Smart Chickens como plantillas en blanco.
+ **Reactivo fluido:** canaliza un fluido al tanque integrado, a menudo desde un Avian Fluid Converter.
+ **Reactivo químico:** mete un químico o gas de Mekanism en el búfer interno, directamente o a través de un Avian Chemical Converter. Si hay reactivos de los dos tipos, la máquina prefiere el búfer químico.
+ **Salida:** se consumen un Smart Chicken y el reactivo necesario para crear el huevo de aparición del pollo correspondiente. Ese pollo pone el huevo líquido o químico equivalente.
+ **Transporte adyacente:** la máquina puede extraer fluidos y químicos compatibles de tanques, tuberías, tubos o convertidores adyacentes.
+ **Reactivos en forma de objeto:** haz clic derecho sobre la máquina con el objeto en la mano. No van a las dos ranuras visibles.
+ **JEI y Jade/WTHIT:** la categoría de rociado lista reactivos, costes, RF y huevos de salida, y las superposiciones muestran el reactivo almacenado, la energía y el progreso.

Qué pollos puede crear la vía automática lo decide `allowDousing` en la tabla de cada pollo. Con `general.allowAllLiquidChemicalDousing` activado (el valor por defecto), cualquier pollo cuyo objeto de puesta sea un huevo líquido o químico también se puede crear así. El coste de fluido por ciclo es `liquidDousingCost` (10000 mB por defecto).

El rociado también está basado en datos. Los datapacks y KubeJS pueden añadir o reemplazar recetas del tipo `chickens:avian_dousing`, que además admiten objetos como entrada o resultado. Ver [Soporte de KubeJS](#soporte-de-kubejs).

**Líquido o químico de Mekanism -> huevo -> convertidor con búfer -> Avian Dousing Machine -> pollo dedicado**

![Avian Dousing Machine process](https://i.imgur.com/kSI861D.gif)

#### Boss Chickens mediante rociado

Los Dragon Chickens y Wither Chickens no se pueden criar. Hay que infundirlos en la Dousing Machine.

1. **Pollo base.** Para un Dragon Chicken pon un **Obsidian Chicken** en la ranura de entrada. Para un Wither Chicken pon un **Soul Sand Chicken**.
2. **Búfer especial.** Dragon: inserta botellas de Aliento de Dragón. Wither: inserta Estrellas del Nether. Haz clic derecho sobre la máquina con el objeto en la mano. Cada objeto suma 100 mB y el búfer necesita 1000 mB, es decir, 10 objetos.
3. **Energía.** La máquina consume el RF configurado durante la infusión (10 000 RF por defecto).
4. **Infusión.** Cuando el búfer está lleno y hay RF suficiente, el pollo base se consume y se sustituye por el huevo de aparición del jefe. Un Dragon Chicken pone Huevos de Dragón y un Wither Chicken pone Estrellas del Nether.
5. **Automatiza.** Pon el resultado en un Roost o Henhouse para cultivarlos sin intervención.

Estos dos usan las recetas `chickens:avian_dousing_dragon` y `chickens:avian_dousing_wither`, que puedes quitar o reemplazar.

### Convertidor de Flux y generación de Redstone Flux

![Redstone Flux Eggs](https://i.imgur.com/WklUeVL.png)

El **Redstone Flux Chicken** es una raza de Tier 3 que sale de los pollos Redstone y Glowstone. Pone **Flux Eggs** que contienen RF.

+ Un Flux Egg base almacena 1000 RF.
+ Cada punto de Growth, Gain o Strength por encima de 1 suma 100 RF al huevo, así que un pollo 10/10/10 produce hasta 3700 RF por huevo.
+ Gain también escala la pila del drop, así que un pollo 10/10/10 puede producir tres Flux Eggs por ciclo.
+ El **Avian Flux Converter** procesa un Flux Egg cada vez, guarda la energía en una batería interna y exporta RF a las máquinas o baterías adyacentes. La conversión es uno a uno. Las cáscaras vacías se descartan y el RF almacenado se conserva al romper el bloque.

Montaje típico: un Roost lleno de Redstone Flux Chickens, un Collector y un Avian Flux Converter forman un generador totalmente pasivo.

| Clave | Por defecto | Descripción |
| --- | ---: | --- |
| `general.fluxEggCapacityMultiplier` | `1.0` | Escala el RF almacenado en los Flux Eggs. |
| `general.avianFluxCapacity` | `50000` | Capacidad del convertidor en RF. |
| `general.avianFluxMaxReceive` | `4000` | RF máximo recibido por tick. |
| `general.avianFluxMaxExtract` | `4000` | RF máximo exportado por tick. |
| `general.avianFluxEffectsEnabled` | `true` | Efectos de luz y partículas. Desactivarlo no detiene la transferencia de energía. |

Producción media por Roost con la configuración por defecto, suponiendo alimentación continua y sin bonificaciones extra (el tiempo medio de puesta del Redstone Flux Chicken es de unos 27 000 ticks):

| Instalación | RF/t por Roost | RF/s por Roost |
| --- | ---: | ---: |
| 1 pollo base (1/1/1) | unos 0,04 | unos 0,8 |
| 1 pollo con estadísticas máximas (10/10/10) | unos 4,11 | unos 82,2 |
| 16 pollos con estadísticas máximas (Roost lleno) | unos 65,78 | unos 1315,6 |

Son estimaciones de la documentación del proyecto. La producción real varía con el temporizador aleatorio de puesta y con `roostSpeed`.

#### Roost Generator

El **Roost Generator** no quema nada y funciona con pollos. Cárgalo con Redstone Flux Chickens (hasta 16 en su ranura) y genera FE/t en función del número de aves y de sus estadísticas, exportando la energía a las máquinas adyacentes. Tiene su propia familia de mejoras (Capacity, Efficiency, Output, Exciter, Stabilizer, Surge y Governor), y las claves de su equilibrio empiezan por `general.roostGenerator` en `chickens.toml`, ver [Configuración](#configuración).

| Mejora | Efecto |
| --- | --- |
| Capacity | Duplica el búfer por mejora, hasta cuatro. |
| Efficiency | Un 10 % más de generación por mejora, hasta cuatro. |
| Output | 12,5 puntos más de ratio de salida por mejora, hasta cuatro. |
| Exciter | Un 25 % más de generación, pero suma 20 puntos de oscilación por mejora. Con ocho se activa el overdrive. |
| Stabilizer | Anula 10 puntos de oscilación del Exciter por mejora, hasta un 40 %. |
| Surge | Con el búfer por encima del 75 %, multiplica el ratio de salida por 1,15 por mejora, hasta 1,6x. |
| Governor | Recorta 10 puntos de oscilación positiva del Exciter por mejora y convierte la mitad en generación garantizada. |

***

## Mega Chickens

![Mega Chicken](https://i.imgur.com/2lmsG6r.png)

![Mega Chicken with equipment](https://i.imgur.com/iq5UhW9.png)

El **Mega Chicken** es un pollo de utilidad raro, de gran tamaño y montable, con domesticación, sillas de montar, carga en dos cofres, apariencias según la raza y almacenamiento portátil recuperable.

### Cómo encontrarlo y domesticarlo

+ **Aparición natural rara:** los Mega Chickens se añaden a los biomas que ya tienen pollos vanilla. Primero debe cumplirse una aparición normal de animal, y después una tirada de 1 entre 128 para el Mega Chicken.
+ **Huevo de aparición:** el Mega Chicken Spawn Egg sirve para hacerlo aparecer de forma controlada y para pruebas.
+ **Sin cría:** los Mega Chickens no pueden criarse y no forman parte del árbol de cría de los pollos de recursos.
+ **Domesticación con comida:** dale a un Mega Chicken salvaje objetos de la etiqueta `#minecraft:chicken_food`. La cantidad necesaria es aleatoria, entre 16 y 64 objetos, y depende de la salud, la velocidad de movimiento y la fuerza de salto de cada pollo. Mientras lo domesticas se te muestra la cantidad que falta.

### Montura y carga

+ Un Mega Chicken domesticado se puede montar con una silla de montar normal.
+ Admite hasta dos cofres vanilla, con 27 ranuras cada uno, para un total de 54 ranuras de carga.
+ La pantalla de inventario es de estilo caballo, con equipo y carga, y el dueño gestiona ahí la silla, los cofres y la carga.
+ No se puede quitar un cofre mientras su carga siga ocupada. Vacía antes esa sección.

### Apariencia

#### Apariencia de raza

Los Mega Chickens pueden lucir el aspecto de una raza capturada:

1. Captura un pollo que no sea gallo como Chicken Item. Debe tener exactamente 10/10/10 en Growth, Gain y Strength.
2. El dueño hace clic derecho sobre el Mega Chicken domesticado con ese objeto.
3. El objeto se consume y el Mega Chicken guarda esa raza como apariencia.
4. Si existe `textures/entity/megachicken/<breed>.png`, se usa esa textura. Si no, se usa la textura normal del Mega Chicken domesticado.

![Mega Chicken with a saddle and chests](https://i.imgur.com/T5yOSsl.png)

![Mega Chicken appearance examples](https://i.imgur.com/6imh12c.png)

#### Cajas de skins, skins robóticas y tamaño

+ **Cajas de skins:** hay 13 cajas temáticas (Aviator, Big Brain, Creeper, Deep Dark, Dodo, Duck, Fox, Pink, Rambo, Reptar, Toxic, Valentine's y Zombie). El dueño hace clic derecho sobre el Mega Chicken con una caja para aplicar la skin. Las cajas son drops raros (1 % de probabilidad) del Ender Dragon, el Wither, el Warden y el Elder Guardian.
+ **Skins robóticas:** el dueño puede usar un objeto Robot Chicken o Robot Rooster sobre el Mega Chicken para darle un aspecto robótico.
+ **Tamaño:** una Estrella del Nether hace al Mega Chicken más grande y una botella de Aliento de Dragón lo hace más pequeño, en pasos de 0,4 y con un límite de 2,0 en cada dirección. Cada uso consume el objeto, y solo el dueño puede cambiar el tamaño de uno domesticado.

### Captura, almacenamiento y reviviscencia

+ El Chicken Catcher solo puede capturar un Mega Chicken domesticado, con dueño y que no esté siendo montado.
+ Un Mega Chicken capturado se convierte en un objeto **Mega Chicken** (pila de uno) que guarda su dueño, apariencia, salud y atributos, silla, cofres, carga y otros datos guardados.
+ Un objeto capturado en vivo se puede colocar directamente sobre un bloque, o usar mirando a un bloque.
+ Si un Mega Chicken muere, crea un **objeto de reviviscencia** protegido en lugar del botín de muerte normal. El objeto conserva los datos del Mega Chicken y lo restaura con la salud completa.
+ Para activar un objeto de reviviscencia, sostén una Estrella del Nether en la mano secundaria y haz clic derecho sobre el objeto. La Estrella del Nether se consume. Después haz clic derecho sobre un bloque con el objeto para restaurar al Mega Chicken.
+ Las entidades de objeto de reviviscencia son resistentes al fuego, invulnerables, no tienen gravedad y nunca desaparecen, así que el objeto no se pierde por fuego ni por despawn.
+ Los objetos capturados en vivo no necesitan Estrella del Nether. Solo la forma de muerte/reviviscencia la necesita.

***

## Pollos radiactivos

![Radioactive eggs](https://i.imgur.com/Fj9whGz.png)

El contenido radiactivo es una integración opcional con el **sistema de radiación de Mekanism**. Modern Chickens no añade una mecánica de radiación propia y no necesita Mekanism para la cría básica.

### Razas radiactivas

Las razas de recursos radiactivas incluidas son:

+ **Radioactive Waste Chicken**: produce huevos de residuo radiactivo de Mekanism.
+ **Uranium Chicken**
+ **Yellorium Chicken**
+ **Blutonium Chicken**
+ **Uraninite Chicken**
+ **Plutonium Pellet Chicken**
+ **Polonium Pellet Chicken**
+ **Antimatter Pellet Chicken**

Los químicos y gases de Mekanism se inspeccionan en tiempo de ejecución. Si Mekanism indica que un químico es radiactivo, su Chemical Egg o Gas Egg generado se trata automáticamente como radiactivo, sin lista fija ni editar la configuración. Esto también cubre los químicos radiactivos que añadan otros mods.

### Qué se considera radiactivo

El puente de radiación reconoce:

+ Huevos líquidos, químicos y de gas con contenido radiactivo.
+ Huevos de aparición y Chicken Items capturados de razas radiactivas, y los pollos radiactivos vivos.
+ Fluidos o químicos radiactivos almacenados en el Avian Fluid Converter, el Avian Chemical Converter o la Avian Dousing Machine.

Los objetos de recurso normales que pone o suelta un pollo radiactivo, como un lingote de uranio, no te irradian por sí solos.

### Comportamiento de seguridad

+ **Los pollos radiactivos vivos** muestran partículas de radiación de Mekanism, emiten radiación a su alrededor con la misma intensidad que un huevo radiactivo y son inmunes al daño por radiación de Mekanism.
+ **Los objetos radiactivos en el suelo** (huevos, Chicken Items, huevos de aparición) crean una fuente de radiación de Mekanism de bajo nivel y muestran partículas de aviso. Esas fuentes se eliminan un par de segundos después de que desaparezca el emisor.
+ **Los objetos que llevas** en el inventario, las ranuras de armadura o la mano secundaria suman una cantidad pequeña y limitada de radiación de Mekanism. La dosis se borra cuando no llevas nada radiactivo y estás fuera de toda zona de radiación.
+ **El contenido almacenado** en máquinas compatibles e inventarios cargados emite una fuente pequeña y partículas de aviso mientras el contenido siga dentro.
+ **Romper una Dousing Machine cargada importa.** Su contenido químico radiactivo se derrama mediante la API de radiación de Mekanism al retirar la máquina, así que desmonta con cuidado una instalación radiactiva activa.
+ El escaneo de radiación omite los cofres que aún no se han abierto, para no llenar de botín los cofres de estructuras.

Los huevos líquidos radiactivos muestran un tooltip de peligro y pueden aplicar Wither brevemente cuando los coloca un jugador que no esté en creativo, mientras `general.liquidEggHazardsEnabled` esté activado. Los huevos químicos y de gas muestran su peligro radiactivo en el tooltip. Desactivar esa opción elimina el tooltip y los efectos al colocar los huevos líquidos, pero no detiene la radiación de Mekanism que emiten los objetos radiactivos o el contenido almacenado.

***

## Pollos Void Miner

Estos pollos necesitan el mod **Void Miners Remastered**. Añade un Miner Chicken por tier: Amethystine, Aurantium, Azurine, Caerium, Citrinetine, Rosarium y Rubetine.

+ **No se pueden criar.**
+ **Cómo conseguir uno:** haz clic derecho sobre un pollo normal con el **Frame** del tier que quieras (`voidminersremastered:<tier>_frame`, por ejemplo el Amethystine Frame) y se convierte en ese Miner Chicken. El Frame se consume.
+ **Producción:** un Miner Chicken siempre pone 24 cristales de su tier, sean cuales sean sus estadísticas, incluso con 10/10/10.
+ **Velocidad:** son muy lentos, así que mantén unos cuantos en Roosts y ten paciencia.

***

## Mods integrados

Las integraciones incluidas solo se registran cuando su mod está cargado, así que cada pollo de abajo solo aparece si el mod correspondiente (o el recurso que produce) existe en tu instancia. El catálogo exacto depende de tus mods. JEI y el Analyzer son las referencias fiables dentro del juego.

También aparecen pollos de metal para lingotes comunes (cobre, estaño, zinc, plomo, níquel, plata y similares) cuando existe el lingote correspondiente. El mod no inventa pollos para mods desconocidos: solo existen los pollos escritos en el mod, en `custom_chickens.toml` o en KubeJS. Si quieres uno para un mod que no aparece en la lista, ver [Pollos personalizados](#pollos-personalizados).

| Mod | Pollos |
| --- | --- |
| Applied Energistics 2 | Certus Quartz, Charged Certus, Silicon, Fluix, Sky Stone |
| Circuitos de Applied Energistics 2 | Printed Silicon, los procesadores Logic, Calculation y Engineering con sus Printed Circuits, y los procesadores de Advanced AE, ExtendedAE y MEGA Cells |
| Extended AE / Advanced AE | Entro Alloy, Quantum Alloy, Entro Crystal |
| Applied Fluix / Applied Generators | Applied Fluix Crystal, Ember Crystal |
| Mekanism | Fluorite, HDPE Pellet, Plutonium Pellet, Polonium Pellet, Antimatter Pellet |
| Mekanism Extras | Lingotes, fluidos y químicos de Naquadah |
| EvilCraft | Blood |
| Just Dire Things | Celestigem, Eclipse Alloy, Time Crystal |
| Industrial Foregoing | Plastic, Rubber |
| Avaritia | Neutron Pile, Infinity Ingot |
| RFTools Base | Dimensional Shard |
| Beyond Dimensions | Shattered Space-Time Crystal |
| Applied Flux | Redstone Crystal |
| SpectreThings / Irregular Implements | Ectoplasm (un único pollo consolidado cuando está cualquiera de los dos mods) |
| Draconic Evolution | Small Chaos Fragment |
| Mystical Agriculture | Esencias Inferium, Prudentium, Tertium, Imperium, Supremium e Insanium |
| Addons de Mystical Agriculture | Un pollo por cada esencia de tier de los addons que tengas (Soulium, Awakened Supremium, Awakened Draconium, Lightium, Ornium, Ouranium, Tornium) más un pollo de Soulstone Cobble |
| Powah | Uraninite |
| Flux Networks | Flux Dust |
| Actually Additions | Black Quartz, Restonia, Diamatine, Emeradic, Enori, Palis y Void Crystals |
| Extreme Reactors | Yellorium, Graphite, Cyanite y Blutonium |
| Ender IO | Electrical Steel, Energetic Alloy, Vibrant Alloy, Redstone Alloy, Conductive Iron, Pulsating Iron, Dark Steel, Soularium |
| Ender IO Evolution | Construction Alloy, Crude Steel, Crystalline Alloy, Crystalline Pink Slime, Energetic Silver, Melodic Alloy, Stellar Alloy, Vivid Alloy |
| Immersive Engineering | Recursos de lingotes y fluidos registrados, incluido el contenido relacionado con el uranio cuando está presente |
| Thaumaturge | Thaumium, Void Metal, Alchemical Brass, Quicksilver, Amber, Alumentum, Salis Mundus, Cinnabar, los siete cristales de mina y los clústeres nativos (Iron, Copper, Gold, Tin, Lead, Silver, Cinnabar y Quartz) |
| Astral Sorcery | Stardust, Starmetal, Rock Crystal, Celestial Crystal, Aquamarine, Resonating Gem, Lumen Crystal |
| Ultimate Armoury: Tools And Weapons | JoanFoite, Mushashite, Nadienite, Steel |
| Allthemodium | Allthemodium, Vibranium, Unobtainium y las tres aleaciones que los combinan |
| Void Miners Remastered | Un Miner Chicken por tier, ver [Pollos Void Miner](#pollos-void-miner) |
| Energized Power, Ad Astra, Oritech, Twilight Forest, Mystical Extended Tier, Extended Crafting, Create Encased, Masterful Botany, Extra Botany | Más metales al estilo del Bronze Chicken |
| Vanilla | Fragmentos de Amatista, Estrellas del Nether, Huevos de Dragón, Varas de Breeze, Ladrillos de Resina (solo Minecraft 26.1.2) y el Door Chicken con una variante para cada tipo de madera (ver [Variantes de madera](#variantes-de-madera-y-el-breeze-chicken)) |

Los Dragon Chickens y Wither Chickens son especiales: se hacen con la Avian Dousing Machine, ver [Máquinas aviares](#máquinas-aviares).

![Look at all these chickens](https://media1.tenor.com/m/hRVtp7V06GQAAAAd/look-at.gif)

***

## Pollos personalizados

![Custom Chickens](https://i.imgur.com/3jxZfxf.gif)

Puedes editar pollos existentes y añadir pollos nuevos sin recompilar el mod. Después de la primera ejecución, Modern Chickens genera `config/custom_chickens.toml`, que contiene todas las tablas `[chickens.<name>]` de serie y es también donde van tus propios pollos. Las opciones globales están en `config/chickens.toml` (ver [Configuración](#configuración)).

### Flujo de trabajo

1. Inicia el cliente o el servidor dedicado una vez para que se creen los archivos.
2. **Cierra Minecraft por completo** antes de editar. Los archivos no se recargan en caliente.
3. Respeta los tipos de TOML: los booleanos son `true`/`false`, los números van sin comillas y el texto entre comillas.
4. Guarda y reinicia. En un servidor dedicado, edita los archivos del servidor, porque su `custom_chickens.toml` decide el catálogo que ven los jugadores.
5. Si algo no aparece, revisa el registro en busca del primer aviso. Las entradas no válidas se rechazan con un aviso y no impiden que cargue el resto del catálogo.

El nombre de la tabla es el nombre de registro. Ponlo entre comillas si tiene espacios, por ejemplo `[chickens."Steel Chicken"]`. Un nombre de serie edita ese pollo existente en lugar de crear un duplicado. Un nombre nuevo crea un pollo nuevo.

### Editar un pollo de serie

Solo se cambian los campos que escribas. Los campos que falten conservan el valor del mod.

```toml
# Desactivar un pollo
[chickens.DiamondChicken]
enabled = false

# Hacer que el Gold Chicken aparezca de forma natural en el Overworld
[chickens.GoldChicken]
enabled = true
spawnType = "NORMAL"
allowNaturalSpawn = true

# Hacer que el White Chicken ponga tres huesos
[chickens.WhiteChicken]
layItemAmount = 3
dropItemAmount = 1
```

En los pollos de serie, los valores editables son los campos de la primera tabla de abajo. Las texturas y los colores son campos de creación: el aspecto de un pollo incluido lo define el mod.

| Campo | Tipo | Por defecto | Comportamiento |
| --- | --- | --- | --- |
| `enabled` | Booleano | `true` | Activa el pollo en los registros, la cría y la producción. Si un padre está desactivado, también se desactivan las razas que dependen de él. |
| `layCoefficient` | Decimal | `1.0` | Multiplica el tiempo de puesta. Por debajo de 1 es más rápido, por encima de 1 es más lento. |
| `spawnType` | Texto | El de la definición | `NORMAL`, `SNOW`, `END`, `HELL` o `NONE`. Ver [Pollos y cría](#pollos-y-cría). |
| `allowNaturalSpawn` | Booleano | El de la definición | Permite que un pollo con padres entre en los candidatos de aparición natural. Es independiente de `spawnType`. |
| `allowDousing` | Booleano | `false` | Permite que la Avian Dousing Machine cree este pollo a partir de su fluido o químico. Resérvalo para pollos de inicio de progresión intencionados. |
| `parent1`, `parent2` | Texto | El de la definición, o vacío | Padres de cría, sin distinguir mayúsculas. Vacío significa sin padre. Ambos deben resolverse para conservar el linaje. |
| `layItemName` | Texto | El de la definición | Id del objeto que pone el pollo, como `minecraft:bone`. Debe existir en el registro de objetos. |
| `layItemAmount` | Entero | `1` o el de la definición | Objetos por puesta, limitados al tamaño máximo de la pila. |
| `layItemMeta` | Entero | `0` o el de la definición | Variante del huevo líquido. Los objetos normales lo ignoran. |
| `dropItemName` | Texto | El de la definición, o el objeto de puesta | Id del objeto que suelta el pollo al morir. |
| `dropItemAmount` | Entero | `1` o el de la definición | Cantidad del drop de muerte, limitada al tamaño máximo de la pila. |
| `dropItemMeta` | Entero | `0` o el de la definición | Variante del objeto de drop de muerte cuando se admite. |
| `liquidDousingCost` | Entero | `10000` | Fluido que usa la Dousing Machine, normalmente en mB. Como mínimo 1. |

### Crear un pollo nuevo

Una tabla nueva usa los mismos campos más los de presentación de abajo.

| Campo | Obligatorio | Tipo | Comportamiento |
| --- | --- | --- | --- |
| Nombre de la tabla | Sí | Texto | Nombre de registro único. |
| `id` | No | Entero | Id de registro positivo. Si lo omites, se asigna el siguiente libre. Los ids duplicados se rechazan. |
| `texture` | Salvo que sea generada | Resource location | Textura en el mundo. Las rutas se normalizan a minúsculas. |
| `itemTexture` | No | Resource location | Sprite del Chicken Item y de JEI. Al usarlo, el sprite se mantiene exactamente como se dibujó, sin tinte. |
| `layItemName` | Sí | Resource location | Objeto que pone el pollo. Ya debe existir. |
| `layItemAmount`, `layItemMeta` | No | Entero | Cantidad (1 por defecto) y variante del huevo líquido (0 por defecto). |
| `dropItemName`, `dropItemAmount`, `dropItemMeta` | No | | Drop de muerte. Si se omite, se usa el objeto de puesta. |
| `backgroundColor` | No | Hex o decimal | Color como `#RRGGBB`, `RRGGBB` o decimal. Blanco por defecto. |
| `foregroundColor` | No | Hex o decimal | Color de acento. Amarillo por defecto. |
| `parent1`, `parent2` | No | Texto | Nombres de pollos existentes. Ambos deben resolverse para que la cría siga configurada. |
| `spawnType` | No | Texto | `NORMAL`, `SNOW`, `END`, `HELL` o `NONE`. `NORMAL` por defecto. |
| `layCoefficient` | No | Decimal | 1.0 por defecto. Los valores negativos pasan a 0. |
| `displayName` | No | Texto | Nombre literal en el juego. |
| `generatedTexture` | No | Booleano | Si es true, se permite la textura del pollo blanco como alternativa y el pollo se tiñe con los dos colores. |
| `enabled` | No | Booleano | true por defecto. |
| `allowNaturalSpawn` | No | Booleano | Permite que un pollo con padres entre en la aparición natural. |
| `allowDousing` | No | Booleano | Permite que la Dousing Machine lo cree. |

```toml
[chickens."Copper Chicken"]
texture = "chickens:textures/entity/copperchicken.png"
itemTexture = "chickens:textures/item/chicken/copperchicken.png"
layItemName = "minecraft:copper_ingot"
layItemAmount = 4
dropItemName = "minecraft:copper_ingot"
dropItemAmount = 2
backgroundColor = "#b87333"
foregroundColor = "#f8cfa9"
parent1 = "IronChicken"
parent2 = "WaterChicken"
spawnType = "NONE"
layCoefficient = 1.0
displayName = "Copper Chicken"
generatedTexture = false
enabled = true
```

Notas:

+ Las resource locations se normalizan a minúsculas. Entrega tus texturas en minúsculas para evitar problemas en servidores Linux.
+ Si omites `texture`, se usa el sprite del bone chicken cuando `generatedTexture = true`.
+ Si no se puede cargar un `itemTexture`, se registra un aviso y se muestra el marcador de textura que falta de Minecraft.
+ El analizador también acepta las claves anidadas antiguas `lay_item`, `drop_item`, `background_color`, `foreground_color`, `spawn_type`, `lay_coefficient`, `display_name`, `generated_texture` e `item_texture` escritas como claves TOML. Los nombres en camelCase de arriba son los recomendados.
+ Motivos habituales de rechazo de una entrada: falta el id del objeto, resource location mal formada, nombre o id duplicado, una pareja de padres incompleta y un tipo de aparición no válido.

### Overrides con datapacks y scripts

+ **Planes de aparición:** los pesos de aparición natural, el tamaño de camada y la carga de aparición se ajustan por tipo de aparición con archivos de datapack en `data/<namespace>/chickens/spawn_plans/`, ver [Pollos y cría](#pollos-y-cría).
+ **Recetas de rociado:** las recetas `chickens:avian_dousing` son JSON de receta normal, así que un datapack puede añadirlas, reemplazarlas o quitarlas, ver [Soporte de KubeJS](#soporte-de-kubejs).
+ **KubeJS:** un script de inicio puede crear pollos, modificar razas existentes y cambiar los metadatos de los huevos sin tocar los archivos TOML, ver [Soporte de KubeJS](#soporte-de-kubejs). Un pollo de script se puede seguir ajustando desde `custom_chickens.toml` con una tabla parcial.
+ **Recetas que necesitan un huevo o pollo exacto:** usa el [Ingrediente Variant](#ingrediente-variant).

### Archivos antiguos

+ `config/chickens_custom.json` se sigue leyendo por migración, pero las definiciones nuevas deben usar TOML. Sus nombres de campo son los antiguos en snake_case que aparecen arriba.
+ Si un `chickens.toml` antiguo contiene tablas `[chickens.<name>]`, se mueven a `custom_chickens.toml` en el primer inicio y el archivo viejo conserva solo `[general]`.
+ Un `chickens.cfg` antiguo se importa una vez a `chickens.toml` y se conserva como copia de seguridad. Los valores de un `chickens.properties` antiguo se leen como alternativa y nunca se reescriben.
+ Tras la migración, edita solo los archivos TOML. Si los archivos discrepan, `chickens.toml` manda en los valores globales y `custom_chickens.toml` manda en los valores de los pollos.
+ Haz una copia de seguridad antes de ediciones grandes. Si algo falla, restaura el archivo anterior, reinicia y revisa el registro del servidor.

***

## Configuración

Modern Chickens usa estos archivos en la carpeta `config`:

| Archivo | Contenido |
| --- | --- |
| `chickens.toml` | Opciones globales de juego, apariciones, máquinas e integraciones, dentro de `[general]`. |
| `custom_chickens.toml` | Todas las tablas de pollos de serie y tus propios pollos, ver [Pollos personalizados](#pollos-personalizados). |
| `fluid_chicken_aliases.toml` | Reglas de alias opcionales (ver la nota debajo de la tabla). |

El archivo instalado es la fuente de verdad de tu versión, comentarios incluidos. Cierra el juego antes de editar y reinícialo después. La pantalla de configuración del juego edita los dos archivos TOML y valida números y booleanos, pero aun así hace falta reiniciar. No uses los prefijos antiguos `B:`, `I:`, `D:` ni `S:`.

Todas las claves de abajo van dentro de `[general]` en `chickens.toml`, y los valores por defecto son los que trae el mod. Se indican los valores que el juego limita.

```toml
[general]
roostSpeed = 2.0
avianFluxEffectsEnabled = false
```

### Apariciones

| Clave | Por defecto | Comportamiento |
| --- | ---: | --- |
| `spawnProbability` | `10` | Peso base de Modern Chickens en las listas de criaturas vanilla compatibles. Con valores más altos el mod tiene más peso. |
| `minBroodSize` | `1` | Camada natural mínima. Al menos 1 y como máximo 2. |
| `maxBroodSize` | `2` | Camada natural máxima. No menor que el mínimo ni mayor que 2. |
| `netherSpawnChanceMultiplier` | `1.0` | Multiplica el peso de las apariciones `HELL`. |
| `overworldSpawnChance` | `0.02` | Valor heredado, conservado para packs antiguos. Ya no fuerza apariciones junto a los jugadores. |
| `netherSpawnChance` | `0.05` | Valor heredado, igual que el anterior. |
| `endSpawnChance` | `0.015` | Valor heredado, igual que el anterior. |

Para un ajuste más fino usa los datapacks de planes de aparición, ver [Pollos y cría](#pollos-y-cría).

### Producción

| Clave | Por defecto | Comportamiento |
| --- | ---: | --- |
| `alwaysShowStats` | `false` | Muestra siempre las estadísticas de los pollos en las superposiciones de Jade/WTHIT. |
| `roostSpeed` | `1.0` | Velocidad global del Roost. Por encima de 1 es más rápido. |
| `breederSpeed` | `1.0` | Velocidad global del Breeder. Por encima de 1 es más rápido. |
| `scalingDrops` | `true` | Gain escala la producción. Con Gain de 1 a 10 se obtienen 1, 3, 6, 10, 16, 23, 31, 41, 52 o 64 objetos. |
| `disableEggLaying` | `false` | Impide que los pollos vanilla pongan huevos vanilla. No afecta a la producción de Modern Chickens. |
| `collectorScanRange` | `4` | Rango de búsqueda de los Collectors. |
| `roostDropCount` | `64` | Ajuste heredado de producción fija del Roost, conservado por compatibilidad. La producción actual usa las pilas de puesta y el escalado de Gain. |

### Roosters y Nests

| Clave | Por defecto | Comportamiento |
| --- | ---: | --- |
| `roosterAuraMultiplier` | `1.25` | Multiplicador de producción de un aura de gallo activa. Ponlo en 1 para quitar la bonificación. |
| `roosterAuraRange` | `4` | Distancia máxima a la que un Roost encuentra un aura de gallo. Los valores negativos pasan a 0. |
| `nestMaxRoosters` | `1` | Gallos de un mismo Nest que cuentan para el aura (de 1 a 16). |
| `nestSeedDurationTicks` | `1200` | Tiempo de aura de una semilla en ticks. 0 desactiva el aura con semillas. |

### Mechanical Roost y Mechanical Nest

| Clave | Por defecto | Comportamiento |
| --- | ---: | --- |
| `mechanicalNestBaseEnergyPerTick` | `500` | FE/t base que usa un Mechanical Nest mientras potencia al menos un Roost. Los valores negativos pasan a 0. |
| `mechanicalNestEnergyPerRoostPerTick` | `1000` | FE/t extra por cada Roost que potencia. Los valores negativos pasan a 0. |
| `mechanicalNestEnergyCostSpeedIncrease` | `0.35` | Coste de energía añadido por cada Speed Upgrade. Cinco mejoras multiplican el consumo por 2,75. |
| `mechanicalNestRange` | `5` | Rango horizontal fijo del aura. Las Range Upgrades no se aplican. |
| `mechanicalRoostTier1EnergyCost` | `12500` | Coste de operación de una ranura llena de 16 pollos de tier 1. Mínimo 1. |
| `mechanicalRoostTier10EnergyCost` | `650000` | Coste de operación de una ranura llena de 16 pollos de tier 10. Los tiers de 1 a 10 se interpolan linealmente. |
| `mechanicalRoostEnergyCostSpeedIncrease` | `0.15` | Aumento compuesto del coste de energía por cada Speed Upgrade. |

### Ajustes del Roost Generator

| Clave | Por defecto | Comportamiento |
| --- | ---: | --- |
| `roostGeneratorBaseGeneration` | `50` | La generación es este valor x número de pollos x media de las tres estadísticas. |
| `roostGeneratorCapacity` | `1000000` | Búfer interno. |
| `roostGeneratorBaseOutputRatio` | `0.5` | Fracción de la generación actual que puede salir por tick. |
| `roostGeneratorExciterGenerationBonus` | `0.25` | Bonificación de generación por cada Exciter Upgrade. |
| `roostGeneratorExciterFluctuation` | `0.2` | Oscilación añadida por cada Exciter Upgrade. |
| `roostGeneratorFluctuationIntervalTicks` | `100` | Ticks entre cambios de oscilación (100 son cinco segundos). |
| `roostGeneratorEfficiencyBonus` | `0.1` | Bonificación de generación por cada Efficiency Upgrade. |
| `roostGeneratorOutputBonus` | `0.125` | Ratio de salida añadido por cada Output Upgrade. |
| `roostGeneratorStabilizerReduction` | `0.1` | Oscilación del Exciter anulada por cada Stabilizer Upgrade. |
| `roostGeneratorGovernorReduction` | `0.1` | Oscilación positiva eliminada por cada Governor Upgrade, hasta un 40 % en total. |
| `roostGeneratorSurgeBonus` | `0.15` | Bonificación del ratio de salida por cada Surge Upgrade. |
| `roostGeneratorGovernorConversion` | `0.5` | Fracción de la oscilación positiva eliminada que se convierte en generación garantizada. |

### Máquinas aviares y huevos

| Clave | Por defecto | Comportamiento |
| --- | ---: | --- |
| `avianFluxEffectsEnabled` | `true` | Luz y partículas del Flux Converter. La transferencia de energía sigue activa. |
| `fluxEggCapacityMultiplier` | `1.0` | Escala el RF de los Flux Eggs. Los valores negativos pasan a 0. |
| `avianFluxCapacity` | `50000` | Capacidad del Flux Converter. Mínimo 1. |
| `avianFluxMaxReceive` | `4000` | RF aceptado por tick. Los valores negativos pasan a 0. |
| `avianFluxMaxExtract` | `4000` | RF exportado por tick. Los valores negativos pasan a 0. |
| `avianFluidConverterCapacity` | `8000` | Búfer de fluido, normalmente en mB. Mínimo 1. |
| `avianFluidConverterTransferRate` | `2000` | Transferencia de fluido por tick. Los valores negativos pasan a 0. |
| `avianFluidConverterEffectsEnabled` | `true` | Efectos visuales del Fluid Converter. El procesamiento sigue activo. |
| `avianChemicalConverterCapacity` | `8000` | Búfer de químicos. Mínimo 1. |
| `avianChemicalConverterTransferRate` | `2000` | Transferencia de químicos por tick. Los valores negativos pasan a 0. |
| `avianChemicalConverterEffectsEnabled` | `true` | Efectos visuales del Chemical Converter. El procesamiento sigue activo. |
| `liquidEggHazardsEnabled` | `true` | Efectos y tooltips de peligro de los huevos líquidos, químicos y de gas peligrosos. |
| `incubatorEnergyCost` | `10000` | Energía por operación de la Incubator. Mínimo 1. |
| `incubatorCapacity` | `100000` | Capacidad de energía de la Incubator. Mínimo 1. |
| `incubatorMaxReceive` | `4000` | Energía recibida por tick por la Incubator. Mínimo 1. |

### Huevos dinámicos y rociado

| Clave | Por defecto | Comportamiento |
| --- | ---: | --- |
| `enableFluidChickens` | `true` | Registra huevos líquidos para los fluidos. |
| `enableChemicalChickens` | `true` | Registra huevos químicos de Mekanism cuando Mekanism está presente. |
| `enableGasChickens` | `true` | Registra huevos de gas de Mekanism cuando Mekanism está presente. |
| `allowAllLiquidChemicalDousing` | `true` | Permite que la Dousing Machine cree cualquier pollo cuyo objeto de puesta sea un huevo líquido o químico, incluso sin `allowDousing`. |
| `autoRegisterFluidChickens` | `false` | Heredada de versiones anteriores. En el código actual se lee pero no se usa, porque los pollos de fluidos automáticos se eliminaron en la 2.7.8. |

El archivo opcional `fluid_chicken_aliases.toml` tiene una tabla `[aliases]` que asocia el id de registro de un fluido con uno canónico, con un `*` final como comodín (por ejemplo `"evolvedmekanism:molten_*" = "alltheores:molten_*"`). Estaba pensado para el descubrimiento automático de pollos de fluidos, así que, al haber desaparecido esa función, en el código actual no tiene efecto visible.

### Opciones por pollo

Las tablas `[chickens.<name>]` de `custom_chickens.toml` están documentadas en [Pollos personalizados](#pollos-personalizados).

### Orden de arranque

1. Se crea o carga `chickens.toml`, y se importan los valores globales antiguos si hace falta.
2. Se crea o carga `custom_chickens.toml`.
3. Se construye el catálogo incluido.
4. Se leen las tablas TOML nuevas. Los nombres existentes sobrescriben los pollos de serie y los nombres nuevos se crean.
5. Los pollos de KubeJS se unen al catálogo, después se aplican las opciones por pollo y se resuelven los padres.
6. Se registra el catálogo y se actualizan los planes de aparición natural.

***

## Soporte de KubeJS

Todo lo que Modern Chickens expone a KubeJS, con ejemplos que funcionan. Se probó con `kubejs-neoforge-2101.7.2-build.368` y `rhino-2101.2.8-build.91` (Minecraft 1.21.1, NeoForge). No hay que instalar nada más: el plugin de KubeJS viene dentro del jar de Modern Chickens y solo se carga cuando KubeJS está presente.

| Qué | Punto de entrada | Carpeta de scripts |
| --- | --- | --- |
| [Registrar pollos](#registrar-pollos) | `ChickensEvents.registry` | `kubejs/startup_scripts/` |
| [Overrides del pack](#overrides-del-pack) | `ChickensEvents.registry` | `kubejs/startup_scripts/` |
| [Semillas del Nest](#semillas-del-nest) | `ServerEvents.tags('item', ...)` | `kubejs/server_scripts/` |
| [Recetas de Avian Dousing](#recetas-de-avian-dousing) | `event.recipes.chickens.avian_dousing` | `kubejs/server_scripts/` |
| [Ingredientes de huevo o pollo exacto](#ingrediente-variant) | `variant.kind(...).chickenid(...)` | `kubejs/server_scripts/` |

### Registrar pollos

```js
ChickensEvents.registry(event => {
    event.create('dirt_chicken')
        .displayName('Dirt Chicken')
        .layItem('minecraft:dirt')
        .dropItem('minecraft:dirt', 2)
        .spawnType('NORMAL')
        .primaryColor(0x8B4513)
        .secondaryColor(0x654321)
        .layCoefficient(1.0)
})
```

#### Cuándo se ejecuta el evento

El evento se lanza una sola vez durante la configuración del mod (`FMLCommonSetupEvent`), cuando ya existen todos los objetos del juego y después de leer `custom_chickens.toml`. Es mucho más tarde que los propios scripts de inicio, y por eso los ids de objetos de otros mods se resuelven bien.

+ **`/kubejs reload_startup_scripts` no lo vuelve a ejecutar.** Reinicia el juego después de editar el archivo.
+ El orden de las declaraciones dentro del evento no importa. Los padres se resuelven cuando ya se han creado todos los pollos.

#### Orden de carga

1. Pollos incluidos en el mod
2. `config/custom_chickens.toml`
3. **Este evento** (incluidos los metadatos de huevos)
4. El paso de configuración por pollo
5. Se finalizan los overrides de KubeJS, así que los cambios de script ganan a la configuración heredada

Por tanto, los scripts pueden usar como padres tanto los pollos incluidos como los del TOML, y el paso de configuración sigue aplicándose a los pollos de script. Una tabla parcial en `custom_chickens.toml` actúa como override:

```toml
[chickens.dirt_chicken]
layCoefficient = 2.0
allowDousing = true
```

Una tabla completa (que incluya el objeto de puesta) con el mismo nombre que un pollo de script gana sin más y la definición del script se omite con un aviso. Usa las tablas TOML de pollos de script solo para overrides.

#### event.create(id)

Crea un constructor. El `id` es el nombre de entidad que usa el sistema de cría y `parent1`/`parent2`. Se acepta un namespace y se descarta, así que `'dirt_chicken'` y `'chickens:dirt_chicken'` son el mismo pollo. Los nombres se comparan sin distinguir mayúsculas. Si un nombre ya existe (incluido, de TOML o de otro script), se registra en el log y se omite en lugar de reemplazar al original.

`event.exists(name)` y `event.getNames()` están disponibles por si un pack necesita ramificar según lo que ya está registrado.

#### Referencia del constructor

##### .layItem(item) / .layItem(item, count) (obligatorio)

Lo que produce el pollo al poner. Acepta cualquier notación de objetos de KubeJS:

```js
.layItem('minecraft:diamond')
.layItem('minecraft:iron_ingot', 3)
.layItem('4x minecraft:gold_nugget')
```

Un pollo sin objeto de puesta se rechaza con un aviso en el log.

##### .dropItem(item) / .dropItem(item, count)

Lo que suelta el pollo al morir. Por defecto es el objeto de puesta.

##### .displayName(name)

Nombre que se muestra en el juego. Si se omite, se deriva del id (`dirt_chicken` pasa a `Dirt Chicken`, `DirtChicken` pasa a `Dirt Chicken`). Funcionan los códigos de formato con el signo de sección.

##### .parent1(name) / .parent2(name) / .parents(a, b)

Padres de cría, por nombre de pollo. Hacen falta los dos para que el pollo se pueda criar. Si defines solo uno, se borran los datos de cría con un aviso. Usar el mismo padre dos veces es válido. Los padres pueden definirse más tarde en el mismo evento, en otro script, en `custom_chickens.toml` o por el propio mod.

##### .tier(level)

Opcional. Por defecto el tier se deriva como en vanilla, `max(parent1.tier, parent2.tier) + 1`, o `1` sin padres, y normalmente es lo que quieres. Fíjalo solo para hacer un pollo más raro o más común de lo que implica su linaje.

El tier controla tres cosas: la probabilidad de cría (más tier, descendencia más rara), el tiempo de puesta (`6000 x tier x layCoefficient` ticks como mínimo) y la aparición natural (solo aparece el tier 1, salvo con `.allowNaturalSpawn(true)`).

##### .spawnType(type)

Por defecto es `'NONE'` (solo cría y creativo). Los valores desconocidos pasan a `'NONE'` con un aviso.

| Tipo | Dónde |
| --- | --- |
| `NORMAL` | Biomas del Overworld que no son nevados |
| `SNOW` | Biomas con la etiqueta `#c:is_snowy` |
| `HELL` | El Nether (además hace al pollo inmune al fuego) |
| `END` | El End |
| `NONE` | Nunca aparece de forma natural |

##### .allowNaturalSpawn(boolean)

Permite que un pollo por encima del tier 1 aparezca de forma natural. Sin esto, solo aparecen en el mundo los pollos de tier 1 con un tipo de aparición distinto de `NONE`.

##### .spawnWeight(number)

Cambia la parte de esta raza dentro de su lista de aparición natural. Los valores más altos son más comunes en relación con otras razas del mismo tipo de aparición. `0` quita la raza de la aparición natural pero la deja registrada.

##### .primaryColor(color) / .secondaryColor(color)

Colores del cuerpo y del acento de la textura generada. Acepta `0xRRGGBB`, `'#RRGGBB'` o `'0xRRGGBB'`. Los valores por defecto son blanco (`0xFFFFFF`) y amarillo (`0xFFFF00`). Los valores fuera de rango vuelven al valor por defecto con un aviso.

##### .layCoefficient(value)

Multiplicador aplicado a la **espera entre huevos**, no al ritmo: `minLayTime = 6000 x tier x layCoefficient` ticks. Por tanto, **menos es más rápido**.

```js
.layCoefficient(0.5)   // pone el doble de a menudo
.layCoefficient(3.0)   // pone una tercera parte de las veces
```

##### .generatedTexture(boolean) / .texturePath(path)

Por defecto el pollo recolorea el sprite base con los dos colores. Para usar tu propia textura, pon el PNG en `kubejs/assets/<namespace>/textures/entity/` y apunta a él:

```js
.generatedTexture(false)
.texturePath('kubejs:textures/entity/my_chicken.png')
```

Las texturas son de 64x32 y siguen el UV del pollo vanilla. Si usas `.texturePath(...)` sin `.generatedTexture(...)`, la generación se desactiva automáticamente.

##### .itemTexture(path)

Sprite de inventario personalizado para el Chicken Item. Al definirlo también se desactiva el tinte heredado, de modo que el sprite se ve exactamente como lo hiciste.

##### .allowDousing(boolean) / .liquidDousingCost(mB)

Incluye al pollo en la vía automática de Avian Dousing, donde la máquina deduce el resultado a partir del fluido o químico almacenado, y fija cuánto fluido consume cada ciclo (10 cubos por defecto). Las recetas escritas a mano no necesitan esto, ver [Recetas de Avian Dousing](#recetas-de-avian-dousing).

##### .enabled(boolean)

Registra el pollo pero lo mantiene desactivado, útil para interruptores a nivel de pack. Un pollo también queda desactivado de forma implícita si lo está alguno de sus padres.

##### .id(number)

Id de registro numérico opcional. **No lo toques salvo que estés migrando un mundo antiguo.** Los ids se derivan del nombre del pollo (en el rango de 6 000 000 en adelante, lejos del catálogo incluido y de los rangos dinámicos de fluidos, químicos y gases), lo que los mantiene estables ante ediciones de scripts, cambios en el orden de carga y actualizaciones del mod. Un id solicitado que ya esté ocupado vuelve al derivado.

#### Overrides del pack

El mismo evento de inicio puede cambiar razas existentes y el linaje de los pollos de fluidos y químicos. Estas llamadas se aplican después del paso de configuración heredado por pollo.

```js
ChickensEvents.registry(event => {
    // Add or replace a vanilla teaching item mapping.
    event.teach('minecraft:paper', 'IronChicken')

    // Change any registered breed. A zero spawn weight removes it from natural
    // spawn selection while keeping the breed available for breeding/items.
    event.modify('IronChicken')
        .parents('CoalChicken', 'SmartChicken')
        .layItem('minecraft:iron_nugget')
        .spawnWeight(4)

    // Override the breeding path for a fluid breed.
    event.fluid('minecraft:lava')
        .parents('BlazeChicken', 'WaterChicken')
        .allowDousing(false)

    // Chemical ids use the same fluent surface.
    event.chemical('mekanism:polonium')
        .parents('UraniumChicken', 'LavaChicken')

    // Fluid, chemical and gas eggs all use this metadata entry point.
    event.modifyEgg('minecraft:lava')
        .volume(500)
        .eggColor(0xFF3300)
        .hazards('hot', 'toxic')
})
```

`event.modify(id)` admite `displayName`, `parents` (y `parent1`/`parent2`), `layItem`, `dropItem`, `tier`, `spawnType`, `primaryColor`, `secondaryColor`, `layCoefficient`, `generatedTexture`, `itemTexture`, `enabled`, `allowNaturalSpawn`, `allowDousing`, `liquidDousingCost` y `spawnWeight`. `spawnWeight(0)` es la desactivación explícita de la aparición natural. `clearParents()` y `clearSpawnWeight()` deshacen una pareja de padres o un override de peso. `event.fluid(id)` y `event.chemical(id)` admiten `parents` (y `parent1`/`parent2`), `clearParents`, `allowDousing` y `spawnWeight`.

`event.modifyEgg(id)` acepta el id de un recurso fluido, químico o de gas. `.volume(mB)` y `.eggColor(color)` cambian el huevo. `.hazards(...)` reemplaza el conjunto completo de peligros y `.clearHazards()` quita todas las marcas. Las marcas válidas son `hot`, `toxic`, `corrosive`, `radioactive` y `magical`.

`event.teach(trigger, chickenName)` hace que, al hacer clic derecho sobre un pollo vanilla o Smart Chicken con ese objeto, se convierta en la raza indicada.

#### Semillas del Nest

La ranura de semillas del Nest acepta la etiqueta de objetos `chickens:nest_seeds`. Por defecto contiene los cuatro objetos de semilla vanilla, y KubeJS puede ampliarla durante la carga de etiquetas del servidor:

```js
ServerEvents.tags('item', event => {
    event.add('chickens:nest_seeds', 'minecraft:torchflower_seeds')
    event.add('chickens:nest_seeds', 'example:breeding_seed')
})
```

Esto actualiza a la vez el menú, la validación de ranuras de automatización y la comprobación de semillas del Nest en el servidor.

#### Ejemplo completo

```js
ChickensEvents.registry(event => {

    event.create('dirt_chicken')
        .displayName('Dirt Chicken')
        .layItem('minecraft:dirt')
        .dropItem('minecraft:dirt', 2)
        .spawnType('NORMAL')
        .primaryColor(0x8B4513)
        .secondaryColor(0x654321)

    event.create('grass_block_chicken')
        .displayName('Grass Block Chicken')
        .layItem('minecraft:grass_block')
        .parents('dirt_chicken', 'dirt_chicken')
        .primaryColor('#7CFC00')
        .secondaryColor('#228B22')
        .layCoefficient(0.8)

    event.create('crafting_table_chicken')
        .displayName('Crafting Table Chicken')
        .layItem('minecraft:crafting_table')
        .dropItem('4x minecraft:oak_planks')
        .parent1('grass_block_chicken')
        .parent2('dirt_chicken')
        .tier(4)
        .primaryColor('#C4A574')
        .secondaryColor('#8B4513')
        .layCoefficient(3.0)

    event.create('terracotta_chicken')
        .displayName('Terracotta Chicken')
        .layItem('minecraft:terracotta')
        .parents('dirt_chicken', 'dirt_chicken')
        .primaryColor('#985E43')
        .secondaryColor('#6D4534')
        .allowDousing(true)
        .liquidDousingCost(4000)
})
```

### Recetas de Avian Dousing

`chickens:avian_dousing` es un tipo de receta normal del servidor. El plugin de KubeJS del mod registra un esquema de receta equivalente, así que la sintaxis de constructor funciona sin ninguna preparación en el pack. Las recetas se recargan con `/reload`.

```js
ServerEvents.recipes(event => {
  event.recipes.chickens.avian_dousing(
    'GoldChicken',                                            // result
    'IronChicken',                                            // input
    { type: 'item', id: 'minecraft:gold_ingot', amount: 4 }   // reagent
  ).energy(10000).id('mypack:iron_to_gold_chicken')
})
```

Argumentos, en orden:

| Argumento | Tipo | Notas |
| --- | --- | --- |
| `result` | nombre de pollo o id de objeto | Obligatorio |
| `input` | nombre de pollo o id de objeto | Obligatorio |
| `reagent` | objeto | Obligatorio. `{ type, id, amount }` |
| `energy` | entero | Cuarto argumento opcional, por defecto `10000` RF. Alias: `.energy(n)`, `.energyCost(n)` |

`reagent.type` es `item`, `fluid` o `chemical` (sin distinguir mayúsculas). `reagent.id` es un id de registro con namespace. `reagent.amount` es una cantidad de objetos o un volumen en mB y vale `1` por defecto. Puedes omitir `.id(...)`: el esquema deriva uno a partir del resultado.

#### Nombres de pollo frente a ids de objeto

`input` y `result` se resuelven primero como nombre de pollo y después como id de objeto, así que ambos funcionan en cualquiera de las dos posiciones:

```js
event.recipes.chickens.avian_dousing(
  'GoldChicken', 'IronChicken',                                 // chicken -> chicken
  { type: 'item', id: 'minecraft:gold_ingot', amount: 4 }
)

event.recipes.chickens.avian_dousing(
  'minecraft:diamond', 'DiamondChicken',                        // chicken -> item
  { type: 'fluid', id: 'minecraft:lava', amount: 1000 }
).energy(20000)

event.recipes.chickens.avian_dousing(
  'minecraft:grass_block', 'minecraft:dirt',                    // item -> item
  { type: 'item', id: 'minecraft:bone_meal' }
).energy(2000)
```

Los nombres de pollo son nombres de registro (`IronChicken`, `obsidianChicken`, etc.), y se comparan sin distinguir mayúsculas. En la práctica no hay ambigüedad: los nombres de pollo no son resource locations válidas, y ningún pollo se llama como un id de objeto.

El resultado es siempre un único objeto, el campo `result` no lleva cantidad. Los resultados que son pollos salen como huevos de aparición.

#### Tipos de reactivo

```js
{ type: 'item',     id: 'minecraft:gold_ingot',      amount: 4 }     // items consumed
{ type: 'fluid',    id: 'minecraft:lava',            amount: 1000 }  // mB from the tank
{ type: 'chemical', id: 'mekanism:sulfuric_acid',    amount: 500 }   // mB from the buffer
```

Los reactivos químicos necesitan Mekanism en tiempo de ejecución. La receta se carga sin problema sin él, simplemente nunca se resuelve. Protégela si tu pack se distribuye con y sin Mekanism:

```js
if (Platform.isLoaded('mekanism')) {
  event.recipes.chickens.avian_dousing(
    'FlintChicken', 'CoalChicken',
    { type: 'chemical', id: 'mekanism:sulfuric_acid', amount: 500 }
  ).energy(15000)
}
```

#### JSON directo

Resultado idéntico, y no necesita ningún esquema, lo cual es útil en datapacks:

```js
event.custom({
  type: 'chickens:avian_dousing',
  input: 'IronChicken',
  result: 'GoldChicken',
  reagent: { type: 'item', id: 'minecraft:gold_ingot', amount: 4 },
  energy: 10000
}).id('mypack:iron_to_gold_chicken')
```

#### Quitar recetas

El mod incluye dos: `chickens:avian_dousing_dragon` (Obsidian Chicken más 10 Alientos de Dragón) y `chickens:avian_dousing_wither` (Soul Sand Chicken más 10 Estrellas del Nether).

```js
event.remove({ id: 'chickens:avian_dousing_dragon' })
event.remove({ type: 'chickens:avian_dousing' })
```

#### Generar una cadena

```js
ServerEvents.recipes(event => {
  const chain = [
    ['SandChicken',   'ClayChicken',    'minecraft:clay_ball', 4, 8000],
    ['ClayChicken',   'QuartzChicken',  'minecraft:quartz',    4, 12000],
    ['QuartzChicken', 'DiamondChicken', 'minecraft:diamond',   2, 40000]
  ]

  chain.forEach(([input, result, item, amount, energy]) => {
    event.recipes.chickens.avian_dousing(
      result, input, { type: 'item', id: item, amount: amount }
    ).energy(energy).id(`mypack:dousing/${input.toLowerCase()}_to_${result.toLowerCase()}`)
  })
})
```

### Solución de problemas de KubeJS

+ **No se registró nada.** Revisa el log en busca de `ChickensKubeJS`. Cada pollo rechazado se registra con el motivo (nombre duplicado, falta el objeto de puesta, padre desconocido).
+ **`ChickensEvents is not defined`.** El script no está en `startup_scripts/`, o Modern Chickens no se cargó.
+ **`event.recipes.chickens` es undefined.** El esquema lo registra el plugin de KubeJS del mod durante la carga de datapacks. Revisa `logs/kubejs/server.log` en busca de errores del plugin. `strhercules.chickens.integration.kubejs.ChickensKubeJSPlugin` debería aparecer en `Loaded plugins`.
+ **Los cambios en un script de inicio no hacen nada.** El evento de registro solo se ejecuta al arrancar el juego. `/kubejs reload_startup_scripts` no lo lanza de nuevo.
+ **Una receta de rociado nunca se activa.** Uno de los dos nombres no existe. Los nombres de pollo son nombres de registro, no ids de objeto. Los ids de objeto deben ser objetos registrados.
+ **Un pollo cambió de tipo en un mundo existente.** Pasa si lo renombraste o fijaste `.id(...)` a otro valor. Los ids están ligados al nombre.

Hay copias listas para usar de estos scripts en la carpeta `Examples/KubeJS/` del [repositorio del mod](https://github.com/Modern-Mods/ModernChickens).

***

## Ingrediente Variant

El ingrediente `chickens:variant` hace que una receta pida **un huevo o pollo exacto**. Funciona en recetas de datapack y en recetas de KubeJS.

### Por qué existe

Todos los huevos líquidos, huevos químicos y huevos de gas son el mismo objeto, y también lo son todos los pollos y todos los huevos de aparición de pollo. Lo que distingue a dos huevos son los datos guardados en la pila (componentes del objeto), no el id del objeto. Por eso, un texto de objeto simple como `'chickens:liquid_egg'` coincide con cualquier huevo líquido, y en las recetas de KubeJS no hay manera de escribir los componentes dentro de un texto. El ingrediente `chickens:variant` lo resuelve: indicas la variante con un `kind` y un `chickenid` legibles, y el mod busca la pila correspondiente por ti.

JEI también distingue las variantes: al pulsar R o U sobre un huevo se muestran solo las recetas de ese huevo, no las de todos los huevos.

### Campos

`kind` y `chickenid` son obligatorios los dos. Una receta que omita cualquiera de ellos no se carga, y el mensaje de error indica qué campo falta.

| Campo | Obligatorio | Tipo | Significado |
| --- | --- | --- | --- |
| `type` | Sí | Texto | Siempre `chickens:variant`. |
| `kind` | Sí | Texto | Uno de `liquid_egg`, `chemical_egg`, `gas_egg`, `chicken` o `spawn_egg`. |
| `chickenid` | Sí | Texto | Para los tres tipos de huevo, el id del fluido o químico (por ejemplo `minecraft:water`). Para `chicken` y `spawn_egg`, el nombre del pollo (por ejemplo `DiamondChicken`). |
| `min_growth` | No | Entero | Growth mínimo. Solo se usa cuando `kind` es `chicken`. Por defecto 0. |
| `min_gain` | No | Entero | Gain mínimo. Solo se usa cuando `kind` es `chicken`. Por defecto 0. |
| `min_strength` | No | Entero | Strength mínimo. Solo se usa cuando `kind` es `chicken`. Por defecto 0. |

| `kind` | Con qué coincide |
| --- | --- |
| `liquid_egg` | El Liquid Egg que contiene ese fluido. |
| `chemical_egg` | El Chemical Egg que contiene ese químico de Mekanism. |
| `gas_egg` | El Gas Egg que contiene ese gas de Mekanism. |
| `chicken` | Un Chicken Item de esa raza, opcionalmente con estadísticas mínimas. |
| `spawn_egg` | El huevo de aparición de esa raza. No se comprueban las estadísticas. |

Notas:

+ Los nombres de pollo son los nombres de registro (`DiamondChicken`), los mismos que se usan en el resto del mod. Las pilas se comparan por objeto y raza, así que cualquier Chicken Item de esa raza sirve siempre que cumpla las estadísticas mínimas.
+ Si el fluido, el químico o el pollo no existen en tu instancia (por ejemplo, falta el mod que lo añade), el ingrediente no coincide con nada y la receta nunca funciona. No provoca un cierre inesperado.
+ Las estadísticas mínimas se comprueban con mayor o igual, así que `"min_growth": 5` acepta Growth de 5 a 10.
+ El campo del identificador se llamaba antes `id`. Ese nombre se sigue aceptando como alias heredado, así que los datapacks escritos antes del cambio siguen funcionando. Si están presentes `chickenid` e `id` a la vez, gana `chickenid`. Usa `chickenid` en todo lo nuevo.

### Ejemplos en JSON

Un huevo líquido exacto:

```json
{"type": "chickens:variant", "kind": "liquid_egg", "chickenid": "minecraft:water"}
```

Un pollo con estadísticas mínimas:

```json
{"type": "chickens:variant", "kind": "chicken", "chickenid": "DiamondChicken", "min_growth": 5, "min_gain": 3}
```

Con los tres mínimos escritos:

```json
{"type": "chickens:variant", "kind": "chicken", "chickenid": "DiamondChicken", "min_growth": 5, "min_gain": 3, "min_strength": 0}
```

En una receta de datapack, el objeto va donde la receta espere un ingrediente. Por ejemplo, una receta sin forma que necesita un huevo de agua:

```json
{
  "type": "minecraft:crafting_shapeless",
  "ingredients": [
    {"type": "chickens:variant", "kind": "liquid_egg", "chickenid": "minecraft:water"},
    {"item": "minecraft:coal"}
  ],
  "result": {"id": "minecraft:diamond", "count": 1}
}
```

### Uso en KubeJS

KubeJS tiene un constructor encadenado para este ingrediente, disponible en `kubejs/server_scripts/` como la variable global `variant`. El resultado se puede usar en cualquier sitio donde KubeJS espere un ingrediente: las claves de recetas con forma, las listas de recetas sin forma y las recetas de otros mods.

```js
ServerEvents.recipes(event => {
  event.shapeless('minecraft:diamond', [
    variant.kind('liquid_egg').chickenid('minecraft:water'),
    variant.kind('chicken').chickenid('IronChicken').minGrowth(5).minGain(3).minStrength(1),
    'minecraft:coal'
  ])

  event.shaped('minecraft:sponge', [
    'EEE',
    'ECE',
    'EEE'
  ], {
    E: variant.kind('liquid_egg').chickenid('minecraft:water'),
    C: variant.kind('chicken').chickenid('IronChicken').minStrength(2)
  })
})
```

| Llamada | Obligatoria | Significado |
| --- | --- | --- |
| `.kind('...')` | Sí | Uno de `liquid_egg`, `chemical_egg`, `gas_egg`, `chicken` o `spawn_egg`. |
| `.chickenid('...')` | Sí | El id del fluido o químico, o el nombre del pollo, igual que en el campo JSON `chickenid`. |
| `.minGrowth(n)` | No | Growth mínimo. Solo para `kind` `chicken`. |
| `.minGain(n)` | No | Gain mínimo. Solo para `kind` `chicken`. |
| `.minStrength(n)` | No | Strength mínimo. Solo para `kind` `chicken`. |

El orden de las llamadas es libre: `variant.chickenid('minecraft:water').kind('liquid_egg')` funciona igual que el ejemplo anterior.

`ChickenVariant` es un alias idéntico de `variant`. Úsalo si tu script ya tiene una variable local llamada `variant`.

Si falta `.kind(...)` o `.chickenid(...)`, el constructor lanza un error que nombra la llamada que falta en cuanto se usa en una receta. Un kind desconocido, o una estadística mínima en un kind distinto de `chicken`, también se rechaza con un error claro.

La forma de objeto JSON sigue funcionando también en KubeJS, escrita como objeto de JavaScript donde se espere un ingrediente:

```js
ServerEvents.recipes(event => {
  event.shapeless('minecraft:emerald', [
    {type: 'chickens:variant', kind: 'chicken', chickenid: 'DiamondChicken', min_growth: 5, min_gain: 3}
  ])
})
```

Si un tipo de receta concreto de tu versión de KubeJS no acepta un ingrediente escrito como objeto, escribe la receta completa como JSON directo con `event.custom`, que siempre acepta el formato exacto del datapack:

```js
ServerEvents.recipes(event => {
  event.custom({
    type: 'minecraft:crafting_shapeless',
    ingredients: [
      {type: 'chickens:variant', kind: 'liquid_egg', chickenid: 'minecraft:water'},
      {item: 'minecraft:coal'}
    ],
    result: {id: 'minecraft:diamond', count: 1}
  }).id('mypack:water_egg_to_diamond')
})
```

Consulta [Soporte de KubeJS](#soporte-de-kubejs) para el resto de funciones de KubeJS.

***