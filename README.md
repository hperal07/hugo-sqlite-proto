# hugo-sqlite-proto

Prototipo didáctico: **Hugo** genera HTML estático desde Markdown y **SQLite** trabaja
**solo en tiempo de build** (indexar y agregar). En producción: ficheros estáticos, nada más.

Continuación de la práctica
[P1.2 — Tu mini sitio web con Hugo](https://www.librebits.info/2asir/iaw/mini-sitio-web-con-hugo/).

**Demo en vivo:** [fp-bits.github.io/hugo-sqlite-proto](https://fp-bits.github.io/hugo-sqlite-proto/)

## Hugo build 
El generador de sitios web estático [Hugo](https://gohugo.io/documentation) construye 'las páginas web html (+ css, +javascript)' cuando ejecutas 'hugo serve' desde la terminal.
Ese comando detecta cambios en `content/` y `layouts/` y reconstruye el sitio automáticamente, sin que tengas que parar y volver a arrancar nada.
 
## Idea ([Unix](https://es.wikipedia.org/wiki/Unix): cada pieza hace una cosa, se unen con ficheros, a modo 'tuberías')

```
content/*.md --> tools/index.py --> build/site.db --+--> static/search.json --> navegador (search.js)
 (Markdown)       (parsea + INSERT)   (SQLite, local) +--> data/tags.json -----> Hugo (layouts/index.html)

                                     hugo --> public/   <- lo único que se despliega
```

`build/`, `static/search.json` y `data/tags.json` están en `.gitignore`: se **regeneran** en cada build.

## Requisitos

- [Hugo](https://gohugo.io/installation/) (versión estándar, no hace falta *extended*)
- Python 3.8+ (solo biblioteca estándar: [`sqlite3`](https://docs.python.org/3/library/sqlite3.html), `json`, `re`)
- `make`

## Uso

```bash
make            # == make help
make serve    # índice + servidor local en http://localhost:1313/
make build    # índice + hugo --gc --minify  → public/
make check    # valida que los JSON generados son JSON válido
make clean
make check-invites   # [profesor] invitaciones de colaborador pendientes (gh CLI)
```

## Estructura

```
content/            Markdown con front matter YAML (el borrador no se indexa ni se publica)
layouts/            Plantillas Hugo: baseof, single, list, index + parciales header/footer
static/search.js    Búsqueda en el navegador: vainilla ES6+, estilo funcional
static/style.css    CSS3 con variables y modo oscuro
tools/index.py      Markdown → SQLite → JSON (funciones puras + efectos al final)
Makefile            index · build · serve · check · clean
```

## Dónde mirar

- **SQL como generador de JSON**: `Q_SEARCH` y `Q_TAGS` en `tools/index.py`
  ([JSON1](https://www.sqlite.org/json1.html), `GROUP BY`, `COUNT`).
- **Datos de build en plantillas**: `hugo.Data.tags` en `layouts/index.html`
  ([Hugo data](https://gohugo.io/content-management/data-sources/)).
- **Búsqueda sin servidor**: `static/search.js` ([`fetch`](https://developer.mozilla.org/es/docs/Web/API/Fetch_API),
  [`filter`](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/filter),
  [`normalize`](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/normalize)).

## Ejercicios

1. Añade un post con `tags: [sql]` y comprueba cómo cambia el conteo de etiquetas en la home (`make serve`).
2. `hugo server -D` muestra el borrador, pero la búsqueda no lo encuentra. ¿Por qué? Añade un
   flag `--drafts` a `tools/index.py` para que coincidan.
3. Añade una tabla `words(url, n)` con el número de palabras de cada post y muestra el total en el pie.
4. Cambia la búsqueda para ordenar los resultados por número de coincidencias (sigue siendo una función pura).
5. Despliega `public/` con `rsync` a tu VPS o con GitHub Pages. ¿Qué proceso corre en el servidor? (Ninguno de tuyos.)

## Límites a propósito (KISS)

`tools/index.py` entiende front matter YAML simple (`clave: valor` y `tags: [a, b]`); no TOML ni listas
multilínea. Para algo más serio, usa una biblioteca de YAML: aquí lo importante es el *flujo*.

## Entregable

Haz un **fork** (o clona y crea tu propio repo) de este proyecto, resuelve los `Ejercicios` que quieras
de los de arriba (no hace falta hacerlos todos) y haz **varios commits** a medida que avanzas.

La práctica se considera entregada en el momento en que **invitas al profesor** (usuario de GitHub
`fenix011`) **como colaborador** de tu repositorio. Sigue estos pasos de la documentación oficial de
GitHub en español:
[Invitar a colaboradores a un repositorio personal](https://docs.github.com/es/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository).

No hace falta sFTP ni capturas: con la invitación aceptada, el profesor ya puede clonar tu repo y revisarlo.

---

# RUBRICA DE CALIFICACIÓN
## Criterios de contenido (10 puntos)

### Implementación técnica — 7 puntos

| **Criterio** | **Peso** | **Qué se valora** |
|:---|:---:|:---|
| **Entorno funcionando** | 1p | `make serve`, `make build` y `make check` corren sin errores sobre tu fork/copia |
| **Ejercicios resueltos** | 3p | Al menos 2 de los 5 `Ejercicios` propuestos, funcionando de verdad (no hace falta hacer los 5) |
| **Comprensión del flujo** | 2p | Se entiende cómo encajan `tools/index.py` → SQLite → JSON → Hugo en los cambios hechos (visible en el código o explicado en el README) |
| **Calidad del código añadido** | 1p | Estilo coherente con el proyecto (funciones puras donde aplica, nombres claros) |

### Más allá de lo técnico — 3 puntos

| **Criterio** | **Peso** | **Qué se valora** |
|:---|:---:|:---|
| **Aportación propia** | 1p | Algo más allá del mínimo pedido en los ejercicios elegidos |
| **Documentación del cambio** | 1p | El README (o un commit) explica qué se ha hecho y por qué |
| **Entregable completo y verificable** | 1p | Invitación a `fenix011` aceptada, repo clonable, commits reales |

## Convención en vivo vs. online, con matiz de `git log`

Esta práctica se entrega vía repositorio GitHub: 
- **10/10** — demo en vivo (en el aula) **y** `git log` con trabajo real incremental (varios commits, marcas de
  tiempo realmente separadas, mensajes no genéricos. Es decir, decriptivos de los cambios realizados!).
- **Intermedio (hasta 9/10)** — sin demo en vivo, pero con esa misma evidencia en el `git log`.
- **Tope 7/10** — sin demo en vivo y sin evidencia en el `git log` (un commit, mensajes genéricos o
  timestamps agrupados).

## Escala orientativa

- **Excelente (9-10):** varios ejercicios resueltos y funcionando, código claro, demo en vivo y/o
  `git log` con evidencia real.
- **Notable (7-8.9):** 2+ ejercicios resueltos y funcionando, algún detalle menor.
- **Suficiente (5-6.9):** el entorno corre pero los ejercicios resueltos son mínimos o tienen fallos.
- **Insuficiente (<5):** el entorno no llega a funcionar (`make build` falla) o no hay ningún ejercicio
  resuelto.

## Lista de comprobación rápida (para nosotros, el profesorado :-)

```bash
git clone https://github.com/<alumno>/<repo>.git && cd <repo>
make check && make build
git log --format='%h %ad %s' --date=iso | head -20
```

## Plantilla de feedback

```
## Feedback
- Qué ha ido bien: …
- A mejorar: …
- ¿Has pensado en usar `git` desde la terminal para hacer los cambios... a lo Pro? ;-)
```

## Mis cambios (ejercicios 1 a 5)

- **Ej. 1**: post `consultas-sql.md` con etiqueta `sql`; sube el conteo en la home.
- **Ej. 2**: `index.py --drafts` indexa también los borradores; `make serve` lo usa y `make build` no. Antes, `hugo server -D` mostraba borradores que la búsqueda no encontraba.
- **Ej. 3**: tabla `words(url, n)`, consulta `Q_STATS` y `data/stats.json`; el pie muestra el total.
- **Ej. 4**: la búsqueda ordena por número de coincidencias (funciones puras `occurrences` y `score`).
- **Ej. 5**: workflow de GitHub Actions que indexa, construye y despliega en GitHub Pages. En producción no corre ningún proceso mío: solo ficheros estáticos.
- **Aportación propia**: cada resultado muestra su número de coincidencias.

"Recuerda ... KISS!" :-)

## migrar.py
#!/usr/bin/env python3
"""tools/migrar.py — content/posts/*.md → base de datos SQLite de Chyrp Lite.

Filosofía Unix, como tools/index.py: hace UNA cosa. Lee los Markdown de tu
blog (P1.1), los convierte a las filas que espera Chyrp Lite y las inserta.

  extraer     (disco)  → lista de dicts con lo que dice cada .md
  transformar (PURA)   → dict con la fila de `posts` y sus atributos
  cargar      (SQL)    → INSERT dentro de UNA transacción, sin duplicar

Chyrp Lite guarda cada entrada en dos tablas:
  posts(id, feather, clean, url, pinned, status, user_id, created_at, updated_at)
  post_attributes(post_id, name, value)   ← título, cuerpo y etiquetas (EAV)

Solo biblioteca estándar. Reutiliza split_front_matter y parse_meta de index.py.
Límites (a propósito, KISS): solo entradas de blog (no `pages`), etiquetas
con letras y números, y el cuerpo se copia tal cual (Chyrp Lite entiende Markdown).

Uso:
  python3 tools/migrar.py --destino ~/chyrp-datos/copia.sqlite --simulacro
  python3 tools/migrar.py --destino ~/chyrp-datos/copia.sqlite
"""
import argparse
import json
import re
import sqlite3
import sys
import unicodedata
from datetime import datetime
from pathlib import Path

from index import parse_meta, split_front_matter

# Valor que usa Chyrp Lite para "esta entrada nunca se ha editado".
SQL_DATETIME_ZERO = "1000-01-01 00:00:00"

# --- funciones puras ---------------------------------------------------------

def slugify(texto):
    """'Árbol B' → 'arbol-b' (algo parecido al campo `clean` de Chyrp Lite)."""
    sin_tildes = unicodedata.normalize("NFKD", texto).encode("ascii", "ignore").decode()
    return re.sub(r"[^a-z0-9]+", "-", sin_tildes.lower()).strip("-")


def fecha_chyrp(valor, por_defecto):
    """'2026-10-27' o '2026-10-27T09:30' → '2026-10-27 09:30:00'."""
    m = re.match(r"(\d{4}-\d{2}-\d{2})(?:[T ](\d{2}:\d{2})(?::(\d{2}))?)?", str(valor))
    if not m:
        return por_defecto
    dia, hora_min, seg = m.groups()
    return f"{dia} {hora_min or '00:00'}:{seg or '00'}"


def etiquetas_json(nombres):
    """['sql', 'Árbol B'] → '{"sql":"sql","\\u00c1rbol B":"arbol-b"}'.

    Es el formato exacto con el que el módulo Tags guarda las etiquetas en
    post_attributes: un objeto JSON {nombre: slug}. Sin etiquetas guarda '[]'.
    """
    if not nombres:
        return "[]"
    asociacion = {str(n): slugify(str(n)) for n in nombres}
    # PHP escribe "/" como "\/" y Python no: igualamos los bytes.
    return json.dumps(asociacion, separators=(",", ":")).replace("/", "\\/")


def leer_entrada(path):
    """Un .md → dict con lo que nos interesa. Pura salvo por leer el fichero."""
    front, cuerpo = split_front_matter(path.read_text(encoding="utf-8"))
    meta = parse_meta(front)
    tags = meta.get("tags", [])
    return {
        "slug": path.stem,
        "titulo": meta.get("title", path.stem),
        "fecha": str(meta.get("date", "")),
        "cuerpo": cuerpo.strip(),
        "tags": tags if isinstance(tags, list) else [tags],
        "draft": meta.get("draft", False) is True,
    }


def transformar(entrada, user_id, ahora):
    """Entrada del prototipo → filas para Chyrp Lite. Sin disco ni SQL."""
    slug = slugify(entrada["slug"])
    return {
        "post": {
            "feather": "text",
            "clean": slug,
            "url": slug,
            "pinned": 0,
            "status": "draft" if entrada["draft"] else "public",
            "user_id": user_id,
            "created_at": fecha_chyrp(entrada["fecha"], ahora),
            "updated_at": SQL_DATETIME_ZERO,
        },
        "attrs": {
            "title": entrada["titulo"],
            "body": entrada["cuerpo"],
            "tags": etiquetas_json(entrada["tags"]),
        },
    }

# --- efectos: disco y SQL ----------------------------------------------------

def extraer(origen):
    ficheros = (p for p in sorted(Path(origen).rglob("*.md")) if p.name != "_index.md")
    return [leer_entrada(p) for p in ficheros]


def comprobar_destino(destino):
    """Falla con un mensaje claro si no es una base de datos de Chyrp Lite."""
    if not Path(destino).is_file():
        sys.exit(f"migrar.py: no existe {destino} (instala Chyrp Lite antes)")
    con = sqlite3.connect(destino)
    tablas = {r[0] for r in con.execute("SELECT name FROM sqlite_master WHERE type='table'")}
    con.close()
    if not {"posts", "post_attributes", "users"} <= tablas:
        sys.exit(f"migrar.py: {destino} no parece una base de datos de Chyrp Lite")


def buscar_autor(con, login):
    sql, params = (("SELECT id FROM users WHERE login = ?", (login,)) if login
                   else ("SELECT MIN(id) FROM users", ()))
    fila = con.execute(sql, params).fetchone()
    if fila is None or fila[0] is None:
        sys.exit("migrar.py: no encuentro ese autor en la tabla users")
    return fila[0]


def existe(con, url):
    return con.execute("SELECT 1 FROM posts WHERE url = ?", (url,)).fetchone() is not None


def insertar(con, fila):
    columnas = list(fila["post"])
    cur = con.execute(
        f"INSERT INTO posts({', '.join(columnas)}) VALUES ({', '.join('?' * len(columnas))})",
        [fila["post"][c] for c in columnas])
    con.executemany(
        "INSERT INTO post_attributes(post_id, name, value) VALUES (?, ?, ?)",
        [(cur.lastrowid, nombre, valor) for nombre, valor in fila["attrs"].items()])
    return cur.lastrowid


def cargar(destino, filas, simulacro=False):
    """Inserta lo que falte. Devuelve [(estado, url)]. Una sola transacción."""
    con = sqlite3.connect(destino)
    try:
        with con:  # commit si todo va bien, rollback si algo falla
            resultado = []
            for fila in filas:
                url = fila["post"]["url"]
                if existe(con, url):
                    resultado.append(("omitida", url))
                    continue
                if not simulacro:
                    insertar(con, fila)
                resultado.append(("simulada" if simulacro else "creada", url))
            return resultado
    finally:
        con.close()


def main():
    ap = argparse.ArgumentParser(description="Markdown (P1.1) → SQLite de Chyrp Lite")
    ap.add_argument("--origen", default="content/posts", help="carpeta con los .md")
    ap.add_argument("--destino", required=True, help="fichero .sqlite de Chyrp Lite (¡una COPIA!)")
    ap.add_argument("--autor", help="login del autor en Chyrp Lite (por defecto, el primer usuario)")
    ap.add_argument("--simulacro", action="store_true", help="muestra qué haría, sin escribir")
    args = ap.parse_args()

    comprobar_destino(args.destino)
    entradas = extraer(args.origen)
    ahora = datetime.now().strftime("%Y-%m-%d %H:%M:%S")

    con = sqlite3.connect(args.destino)
    user_id = buscar_autor(con, args.autor)
    con.close()

    filas = [transformar(e, user_id, ahora) for e in entradas]
    resultado = cargar(args.destino, filas, args.simulacro)

    for estado, url in resultado:
        print(f"{estado:9} {url}")
    nuevas = sum(1 for estado, _ in resultado if estado != "omitida")
    print(f"migrar: {len(entradas)} entradas leídas, {nuevas} nuevas, "
          f"{len(entradas) - nuevas} ya estaban")


if __name__ == "__main__":
    main()

## test_migrar.py
"""tools/test_migrar.py — pruebas de las funciones PURAS de migrar.py.

Como `transformar` no toca disco ni SQL, se prueba sola, sin base de datos.
Ejecuta:  make test   (o: python3 -m unittest discover -s tools -v)
"""
import unittest

from migrar import SQL_DATETIME_ZERO, etiquetas_json, fecha_chyrp, slugify, transformar

ENTRADA = {
    "slug": "hola-hugo",
    "titulo": "Hola, Hugo",
    "fecha": "2026-10-27",
    "cuerpo": "Texto con **Markdown**.",
    "tags": ["hugo", "Árbol B"],
    "draft": False,
}


class TestSlugify(unittest.TestCase):
    def test_tildes_y_espacios(self):
        self.assertEqual(slugify("Árbol B"), "arbol-b")

    def test_signos(self):
        self.assertEqual(slugify("¡Hola, Mundo!"), "hola-mundo")


class TestFecha(unittest.TestCase):
    def test_solo_dia(self):
        self.assertEqual(fecha_chyrp("2026-10-27", "X"), "2026-10-27 00:00:00")

    def test_con_hora(self):
        self.assertEqual(fecha_chyrp("2026-10-27T09:30", "X"), "2026-10-27 09:30:00")

    def test_sin_fecha_usa_el_valor_por_defecto(self):
        self.assertEqual(fecha_chyrp("", "2026-11-16 12:00:00"), "2026-11-16 12:00:00")


class TestEtiquetas(unittest.TestCase):
    def test_formato_del_modulo_tags(self):
        self.assertEqual(etiquetas_json(["sql", "Árbol B"]),
                         '{"sql":"sql","\\u00c1rbol B":"arbol-b"}')

    def test_sin_etiquetas(self):
        self.assertEqual(etiquetas_json([]), "[]")

class TestTransformar(unittest.TestCase):
    def setUp(self):
        self.fila = transformar(ENTRADA, user_id=1, ahora="2026-11-16 12:00:00")

    def test_fila_de_posts(self):
        self.assertEqual(self.fila["post"]["clean"], "hola-hugo")
        self.assertEqual(self.fila["post"]["status"], "public")
        self.assertEqual(self.fila["post"]["created_at"], "2026-10-27 00:00:00")
        self.assertEqual(self.fila["post"]["updated_at"], SQL_DATETIME_ZERO)

    def test_atributos(self):
        self.assertEqual(set(self.fila["attrs"]), {"title", "body", "tags"})
        self.assertEqual(self.fila["attrs"]["body"], "Texto con **Markdown**.")

    def test_borrador(self):
        borrador = transformar({**ENTRADA, "draft": True}, 1, "ahora")
        self.assertEqual(borrador["post"]["status"], "draft")

    def test_es_pura(self):
        # Misma entrada, mismo resultado, y la entrada original no cambia.
        self.assertEqual(self.fila, transformar(ENTRADA, 1, "2026-11-16 12:00:00"))
        self.assertEqual(ENTRADA["tags"], ["hugo", "Árbol B"])


if __name__ == "__main__":
    unittest.main()

## Ejercicio que resolví
- **Ej. 1**
- **Ej. 5**

# Migración de Chyrp Lite: de SQLite a MariaDB (P1.3)

Esta rama (`mariadb`) extiende las herramientas del proyecto para permitir volcar los datos de una instancia de **Chyrp Lite** alojada en **SQLite** hacia un servidor **MariaDB**, manteniendo el esquema generado por la propia aplicación.

## Cambios realizados

* **`tools/sqlite2maria.py`**: Script en Python (biblioteca estándar) que actúa como un filtro Unix. Lee el fichero `.sqlite` en modo solo lectura (`mode=ro`) y genera por salida estándar un volcado SQL compatible con MariaDB (`SET NAMES utf8mb4`, `SET FOREIGN_KEY_CHECKS=0`, transacción única con `DELETE` previo e `INSERT` por lotes), omitiendo la tabla efímera `sessions`.
* **`tools/test_sqlite2maria.py`**: Suite de pruebas unitarias (`unittest`) para verificar el comportamiento de las funciones puras de transformación y escape de literales sin necesidad de levantar un servidor de base de datos.
* **`Makefile`**: Se añade el objetivo `maria` (y se registra en `.PHONY`) para automatizar la generación del fichero SQL de volcado (`build/chyrp.sql`) a partir de la ruta indicada en `ORIGEN`.

## Uso

### 1. Ejecutar las pruebas unitarias
```bash
El make test ejecuta lo siguiente correctamente:

python3 -m unittest discover -s tools -v
test_comilla_invertida_dentro (test_sqlite2maria.TestIdent) ... ok
test_comillas_invertidas (test_sqlite2maria.TestIdent) ... ok
test_insert_con_dos_filas (test_sqlite2maria.TestInsert) ... ok
test_lotes (test_sqlite2maria.TestInsert) ... ok
test_barra_invertida_se_escapa (test_sqlite2maria.TestLiteral) ... ok
test_bytes_en_hexadecimal (test_sqlite2maria.TestLiteral) ... ok
test_comilla_simple_se_duplica (test_sqlite2maria.TestLiteral) ... ok
test_nulo_y_numeros (test_sqlite2maria.TestLiteral) ... ok
test_unicode_y_saltos_de_linea_se_conservan (test_sqlite2maria.TestLiteral) ... ok
test_es_pura (test_sqlite2maria.TestVolcado) ... ok
test_tabla_vacia_solo_hace_delete (test_sqlite2maria.TestVolcado) ... ok
test_vacia_antes_de_insertar (test_sqlite2maria.TestVolcado) ... ok
test_volcado_completo (test_sqlite2maria.TestVolcado) ... ok

----------------------------------------------------------------------
Ran 13 tests in 0.001s

OK
