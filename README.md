# Mini SQL — Práctica con el Inspector de bases de datos

Práctica de cierre de la Unidad III: Programación de aplicaciones móviles — Persistencia y acceso a datos, de la materia **Desarrollo de Aplicaciones Móviles**.

| | |
|---|---|
| **Alumno** | Rubén Morales Reyes |
| **Matrícula** | 250854 |
| **Materia** | Desarrollo de Aplicaciones Móviles |
| **Unidad** | III — Persistencia y acceso a datos |
| **Tema** | Mini SQL con el Inspector de bases de datos |
| **Entrega** | [`Entrega_Mini_SQL_Ruben_Morales_250854.pdf`](Entrega_Mini_SQL_Ruben_Morales_250854.pdf) |

## Qué se hizo

Se resolvieron 8 preguntas con consultas SQL sobre la tabla `email`, cada una con su consulta y su resultado visible en la misma captura del Inspector de bases de datos.

La tabla `email` guarda correos con, entre otros campos, `id`, `subject`, `sender`, `folder`, `starred`, `read` y `received`.

## Resultados

| # | Pregunta | Consulta | Resultado |
|---|---|---|---|
| 1 · 10 pts | ¿Cuántos correos hay en la carpeta spam? | `SELECT COUNT(*) FROM email WHERE folder = 'spam';` | **7 correos** |
| 2 · 10 pts | ¿Cuántos correos están marcados con estrella? | `SELECT COUNT(*) FROM email WHERE starred = 1;` | **4 correos** |
| 3 · 10 pts | ¿Cuántos correos mandó `puck@example.com`? | `SELECT COUNT(*) FROM email WHERE sender = 'puck@example.com';` | **3 correos** |
| 4 · 10 pts | ¿Cuántos asuntos contienen la palabra "love"? | `SELECT COUNT(*) FROM email WHERE subject LIKE '%love%';` | **2 asuntos** |
| 5 · 15 pts | Muestra los 3 correos más recientes, con su asunto. | `SELECT subject, received FROM email ORDER BY received DESC LIMIT 3;` | El primero es el correo insertado en la pregunta 8. De los datos originales, los más recientes son "How now, spirit! whither wander you?" (1665735460) y "Do I entice you?" (1665727707). |
| 6 · 15 pts | ¿Cuántos correos hay en spam que además estén sin leer? | `SELECT COUNT(*) FROM email WHERE folder = 'spam' AND read = 0;` | **2 correos** |
| 7 · 20 pts | ¿Quién es el remitente que más correos mandó, y cuántos mandó? | `SELECT sender, COUNT(*) AS total FROM email GROUP BY sender ORDER BY total DESC;` | **Empate en primer lugar:** `hermia@example.com`, `demetrius@example.com` y `bottom@example.com`, con **6 correos** cada uno. El siguiente, `theseus`, mandó 5. |
| 8 · 10 pts | Inserta un correo tuyo, con tu matrícula en el asunto. | `INSERT INTO email VALUES (NULL, 'Practica SQL - 250854', 'rubenmor@example.com', 'inbox', 0, 0, CURRENT_TIMESTAMP);` | El correo quedó guardado con **id 47** y la matrícula **250854** en el asunto. Verificación: `SELECT * FROM email WHERE subject LIKE '%250854%';` |

**Total: 100 puntos.**

## Consultas completas

```sql
-- 1. Correos en spam
SELECT COUNT(*) FROM email WHERE folder = 'spam';

-- 2. Correos con estrella
SELECT COUNT(*) FROM email WHERE starred = 1;

-- 3. Correos de puck@example.com
SELECT COUNT(*) FROM email WHERE sender = 'puck@example.com';

-- 4. Asuntos con "love"
SELECT COUNT(*) FROM email WHERE subject LIKE '%love%';

-- 5. Los 3 correos más recientes
SELECT subject, received FROM email ORDER BY received DESC LIMIT 3;

-- 6. Correos en spam y sin leer
SELECT COUNT(*) FROM email WHERE folder = 'spam' AND read = 0;

-- 7. Remitente con más correos
SELECT sender, COUNT(*) AS total
FROM email
GROUP BY sender
ORDER BY total DESC;

-- 8. Insertar mi correo
INSERT INTO email
VALUES (NULL, 'Practica SQL - 250854',
  'rubenmor@example.com', 'inbox', 0, 0,
  CURRENT_TIMESTAMP);

SELECT * FROM email WHERE subject LIKE '%250854%';
```

## Archivos

- `Entrega_Mini_SQL_Ruben_Morales_250854.pdf` — Entrega completa (9 páginas): las 8 preguntas, cada una con su consulta y su resultado en captura.
- `README.md` — Este resumen.

## Cómo reproducirlo

1. Abre la app con la base de datos en Android Studio.
2. Ve a **App Inspection → Database Inspector**.
3. Selecciona la base de datos y la tabla `email`.
4. Ejecuta cada consulta en el inspector y compara el resultado con la tabla de arriba.
