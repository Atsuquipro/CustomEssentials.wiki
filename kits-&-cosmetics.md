# ESPAÑOL

Esta página explica todas las opciones de "kits" y "cosmetics" en el archivo `config.yml`.

---

# Kits

Los kits permiten entregar una colección de objetos al jugador.

## Formato

```yml
kits:
  <id>:
    cooldown: <segundos>
    items:
      - MATERIAL
      - MATERIAL:cantidad
```

## Opciones

### `cooldown`

Tiempo de reutilización del kit en **segundos**.

```yml
cooldown: 3600
```

En este ejemplo el jugador deberá esperar **1 hora** para volver a reclamar el kit.

---

### `items`

Lista de objetos que recibirá el jugador.

```yml
items:
  - DIAMOND_SWORD
  - BREAD:10
  - APPLE:5
```

Si no se especifica una cantidad, el plugin entregará **1** objeto.

---

## Ejemplo completo

```yml
kits:
  starter:
    cooldown: 3600
    items:
      - STONE_SWORD
      - BREAD:10
      - COOKED_BEEF:16
```

---

# Cosméticos

Cada cosmético corresponde a un objeto que ejecutará diferentes acciones cuando ocurra un evento.

## Formato básico

```yml
cosmetics:
  sombrero_magico:
    material: PAPER
    name: "&dSombrero mágico"
    lore:
      - "&7Un poderoso sombrero."
```

---

# Configuración básica

## `material`

Material del objeto.

Debe utilizar un nombre válido de Bukkit/Paper.

Ejemplo:

```yml
material: PAPER
```

Lista completa de materiales:

https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html

---

## `name`

Nombre visible del objeto.

Acepta códigos de color utilizando `&`.

```yml
name: "&6Varita Mágica"
```

---

## `lore`

Descripción del objeto.

Cada línea debe ir en una entrada distinta.

```yml
lore:
  - "&7Primera línea"
  - "&eSegunda línea"
```

---

## `custom_model_data`

Custom Model Data del Resource Pack.
Permite utilizar modelos personalizados para los sombreros custom!

```yml
custom_model_data: 1234
```

Este valor es opcional.

---

## `item_model`

Modelo moderno de Minecraft (1.21.4+).
Permite utilizar modelos personalizados para los sombreros custom!

```yml
item_model: "minecraft:magic_wand"
```

Este valor es opcional.

---

# Eventos

Los siguientes eventos pueden utilizarse en sonidos, partículas y efectos.

## `onmove`

Se ejecuta cuando el jugador se mueve.

---

## `onattack`

Se ejecuta cuando el jugador golpea una entidad.

---

## `ondamage`

Se ejecuta cuando el jugador recibe daño.

---

## `onequip`

Se ejecuta cuando el jugador equipa el cosmético.

---

# Sonidos

Permite reproducir sonidos cuando ocurre un evento.

## Formato

```yml
sounds:
  onmove:
    cooldown: 40
    list:
      - block.anvil.use
```

---

## `cooldown`

Tiempo de reutilización en **ticks**.

Minecraft utiliza:

- 20 ticks = 1 segundo

Ejemplo:

```yml
cooldown: 40
```

Equivale a **2 segundos**.

---

## `conditions`

Lista opcional de condiciones utilizando PlaceholderAPI.

Todas las condiciones deben cumplirse para ejecutar la acción.

```yml
conditions:
  - "%player_health% > 10"
  - "%player_level% >= 20"
```

Operadores soportados:

```
>
<
>=
<=
==
!=
```

---

## `list`

Lista de sonidos que se reproducirán.

```yml
list:
  - block.anvil.use
  - entity.player.levelup
```

Lista completa de sonidos:

https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html

---

# Partículas

Genera partículas cuando ocurre un evento.

## Formato

```yml
particles:
  onmove:
    cooldown: 10
    type: CLOUD
    count: 5
```

---

## `cooldown`

Tiempo de reutilización en ticks.

---

## `conditions`

Condiciones utilizando PlaceholderAPI.

```yml
conditions:
  - "%player_health% >= 10"
```

---

## `type`

Tipo de partícula.

```yml
type: FLAME
```

Lista completa:

https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Particle.html

---

## `count`

Cantidad de partículas que aparecerán.

```yml
count: 20
```

---

# Efectos

Permite aplicar efectos de poción al jugador.

## Formato

```yml
effects:
  onmove:
    cooldown: 40
    list:
      - speed:1:40
```

---

## Sintaxis

Cada efecto utiliza el siguiente formato:

```text
efecto:nivel:duración
```

Ejemplo:

```text
speed:2:200
```

Significa:

- Speed II
- 200 ticks (10 segundos)

---

## `cooldown`

Tiempo de reutilización en ticks.

---

## `conditions`

Condiciones utilizando PlaceholderAPI.

```yml
conditions:
  - "%player_health% > 5"
```

---

## `list`

Lista de efectos.

```yml
list:
  - speed:1:40
  - jump_boost:2:100
  - resistance:1:200
```

Lista completa de efectos:

https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html

---

# Condiciones

Las condiciones utilizan PlaceholderAPI.

Ejemplos:

```yml
conditions:
  - "%player_health% > 10"
  - "%player_food_level% >= 15"
  - "%player_level% == 30"
```

Operadores disponibles:

```
>
<
>=
<=
==
!=
```

Si todas las condiciones son verdaderas, la acción se ejecutará.

---

# Ejemplo completo

```yml
cosmetics:
  magic_hat:
    material: PAPER
    name: "&dSombrero mágico"
    lore:
      - "&7Un cosmético de ejemplo"

    custom_model_data: 100

    sounds:
      onmove:
        cooldown: 40
        list:
          - block.amethyst_block.chime

    particles:
      onmove:
        cooldown: 5
        type: ENCHANT
        count: 10

    effects:
      onmove:
        cooldown: 40
        list:
          - speed:1:40
```

# ENGLISH

This page explains all available configuration options for "kits" and "cosmetics" in the `config.yml` file.

---

# Kits

Kits allow you to give players a collection of items.

## Format

```yml
kits:
  <id>:
    cooldown: <seconds>
    items:
      - MATERIAL
      - MATERIAL:amount
```

## Options

### `items`

List of items the player will receive.

```yml
items:
  - DIAMOND_SWORD
  - BREAD:10
  - APPLE:5
```

If no amount is specified, the plugin will give **1** item.

---

## Complete Example

```yml
kits:
  starter:
    cooldown: 3600
    items:
      - STONE_SWORD
      - BREAD:10
      - COOKED_BEEF:16
```

---

# Cosmetics

Each cosmetic is represented by an item that can perform different actions when specific events occur.

## Basic Format

```yml
cosmetics:
  magic_hat:
    material: PAPER
    name: "&dMagic Hat"
    lore:
      - "&7A powerful hat."
```

---

# Basic Configuration

## `material`

The item's material.

It must be a valid Bukkit/Paper material name.

Example:

```yml
material: PAPER
```

Complete list of materials:

https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html

---

## `name`

The display name of the item.

Supports color codes using `&`.

```yml
name: "&6Magic Wand"
```

---

## `lore`

The item's description.

Each line must be placed in a separate list entry.

```yml
lore:
  - "&7First line"
  - "&eSecond line"
```

---

## `custom_model_data`

The item's Custom Model Data.

Allows you to use custom models for custom hats!

```yml
custom_model_data: 1234
```

This option is optional.

---

## `item_model`

Minecraft's modern Item Model (1.21.4+).

Allows you to use custom models for custom hats!

```yml
item_model: "minecraft:magic_wand"
```

This option is optional.

---

# Events

The following events can be used for sounds, particles, and effects.

## `onmove`

Triggered when the player moves.

---

## `onattack`

Triggered when the player attacks an entity.

---

## `ondamage`

Triggered when the player takes damage.

---

## `onequip`

Triggered when the cosmetic is equipped.

---

# Sounds

Allows sounds to be played when an event occurs.

## Format

```yml
sounds:
  onmove:
    cooldown: 40
    list:
      - block.anvil.use
```

---

## `cooldown`

Cooldown in **ticks**.

Minecraft uses:

- 20 ticks = 1 second

Example:

```yml
cooldown: 40
```

Equivalent to **2 seconds**.

---

## `conditions`

Optional list of conditions using PlaceholderAPI.

All conditions must be met before the action is executed.

```yml
conditions:
  - "%player_health% > 10"
  - "%player_level% >= 20"
```

Supported operators:

```
>
<
>=
<=
==
!=
```

---

## `list`

List of sounds to play.

```yml
list:
  - block.anvil.use
  - entity.player.levelup
```

Complete list of sounds:

https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html

---

# Particles

Spawns particles when an event occurs.

## Format

```yml
particles:
  onmove:
    cooldown: 10
    type: CLOUD
    count: 5
```

---

## `cooldown`

Cooldown in ticks.

---

## `conditions`

Conditions using PlaceholderAPI.

```yml
conditions:
  - "%player_health% >= 10"
```

---

## `type`

The particle type.

```yml
type: FLAME
```

Complete list:

https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Particle.html

---

## `count`

The number of particles to spawn.

```yml
count: 20
```

---

# Effects

Allows potion effects to be applied to the player.

## Format

```yml
effects:
  onmove:
    cooldown: 40
    list:
      - speed:1:40
```

---

## Syntax

Each effect uses the following format:

```text
effect:amplifier:duration
```

Example:

```text
speed:2:200
```

This means:

- Speed II
- 200 ticks (10 seconds)

---

## `cooldown`

Cooldown in ticks.

---

## `conditions`

Conditions using PlaceholderAPI.

```yml
conditions:
  - "%player_health% > 5"
```

---

## `list`

List of effects.

```yml
list:
  - speed:1:40
  - jump_boost:2:100
  - resistance:1:200
```

Complete list of effects:

https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html

---

# Conditions

Conditions use PlaceholderAPI.

Examples:

```yml
conditions:
  - "%player_health% > 10"
  - "%player_food_level% >= 15"
  - "%player_level% == 30"
```

Supported operators:

```
>
<
>=
<=
==
!=
```

If all conditions evaluate to true, the action will be executed.

---

# Complete Example

```yml
cosmetics:
  magic_hat:
    material: PAPER
    name: "&dMagic Hat"
    lore:
      - "&7An example cosmetic."

    custom_model_data: 100

    sounds:
      onmove:
        cooldown: 40
        list:
          - block.amethyst_block.chime

    particles:
      onmove:
        cooldown: 5
        type: ENCHANT
        count: 10

    effects:
      onmove:
        cooldown: 40
        list:
          - speed:1:40
```