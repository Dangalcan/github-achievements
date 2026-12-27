# Álbum de logros de GitHub 🏆

**Español** · [English](README.en.md)

[![Portada de la guía con ilustraciones de seis logros](docs/og.png)](https://achievements.dangalcan.com/)

Guía en español de los logros (*achievements*) del perfil de GitHub: cuáles se pueden conseguir hoy, qué niveles tiene cada uno, qué riesgos hay y cuáles ya no volverán.

**[Ver la versión web](https://achievements.dangalcan.com/)**, con ilustraciones y un comprobador de progreso.

*Última revisión: 27 de diciembre de 2026.*

> [!WARNING]
> **Los logros están llegando con retraso.** GitHub [reconoció en septiembre de 2026](https://github.com/orgs/community/discussions/203416) demoras de varios días al concederlos y mostrarlos, sin fecha de solución. En la última revisión el aviso seguía abierto. Si cumples los requisitos y no ves el logro, no repitas la acción: espera.

## Contenido

- [Resumen y niveles](#resumen-y-niveles)
- [Logros que puedes conseguir](#logros-que-puedes-conseguir)
- [Logros que ya no se pueden conseguir](#logros-que-ya-no-se-pueden-conseguir)
- [Riesgos y advertencias](#riesgos-y-advertencias)
- [Por qué no aparece tu logro](#por-qué-no-aparece-tu-logro)
- [Privacidad y visibilidad](#privacidad-y-visibilidad)
- [Insignias que no son logros](#insignias-que-no-son-logros)
- [De dónde salen los datos](#de-dónde-salen-los-datos)
- [Colaborar](#colaborar)

## Resumen y niveles

Algunos logros suben de nivel. El primero es el básico, sin etiqueta. Los siguientes añaden `x2` (bronce), `x3` (plata) y `x4` (oro) a la insignia.

| Logro | Qué cuenta | Básico | Bronce x2 | Plata x3 | Oro x4 |
| --- | --- | ---: | ---: | ---: | ---: |
| [Pull Shark](#pull-shark) | Pull requests tuyos fusionados | 2 | 16 | 128 | 1024 |
| [Pair Extraordinaire](#pair-extraordinaire) | Pull requests fusionados con commits en coautoría | 1 | 10 | 24 | 48 |
| [Galaxy Brain](#galaxy-brain) | Respuestas aceptadas en Discussions | 2 | 8 | 16 | 32 |
| [Starstruck](#starstruck) | Estrellas en un repositorio creado por ti | 16 | 128 | 512 | 4096 |
| [Finishing Touch](#finishing-touch) | Pull requests que mejoran la interfaz de GitHub | 1 | 4 | 16 | 32 |
| [Quickdraw](#quickdraw) | Cerrar un issue o pull request en menos de 5 minutos | 1 | – | – | – |
| [YOLO](#yolo) | Fusionar un pull request sin revisión | 1 | – | – | – |
| [Public Sponsor](#public-sponsor) | Patrocinar a alguien en GitHub Sponsors | 1 | – | – | – |

## Logros que puedes conseguir

### Pull Shark

**Niveles:** 2 · 16 · 128 · 1024 pull requests fusionados.

**Cómo conseguirlo**

1. Elige un proyecto que ya uses: conoces sus fallos y su documentación.
2. Busca issues con la etiqueta [`good first issue`](https://github.com/search?q=label%3A%22good+first+issue%22+state%3Aopen&type=issues).
3. Lee el `CONTRIBUTING.md` y comenta en el issue antes de empezar.
4. Abre un pull request pequeño que resuelva una sola cosa.

**Ten en cuenta**

- Cuentan los pull requests, no los commits. Uno con 50 commits suma uno.
- Subir cambios directamente a `main` no suma.
- Lo que se queda en un fork no cuenta: hay que fusionarlo en el repositorio original.
- Hay testimonios contradictorios sobre si suman los pull requests en tus propios repositorios. GitHub no lo aclara.

**Riesgo:** enviar cambios triviales en masa hace perder tiempo a quienes mantienen el proyecto y puede tratarse como spam.

### Pair Extraordinaire

**Niveles:** 1 · 10 · 24 · 48 pull requests fusionados con coautoría.

**Cómo conseguirlo**

Si has programado algo con otra persona, añádela al final del mensaje del commit, tras una línea en blanco:

```text
Corrige el cálculo del total del carrito

Co-authored-by: Nombre <correo@example.com>
```

**Ten en cuenta**

- El correo debe estar asociado a la cuenta de GitHub de esa persona. Si lo mantiene privado, puede darte su dirección `noreply`. Tienes el detalle en la [documentación oficial](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/creating-a-commit-with-multiple-authors).
- La línea va en el mensaje del commit. En la descripción del pull request no sirve.
- Desde octubre de 2026 [varias personas informan](https://github.com/orgs/community/discussions/210202) de que este logro no se actualiza.

**Riesgo:** añadir a alguien que no ha participado falsea la autoría del código y queda en el historial de Git.

### Galaxy Brain

**Niveles:** 2 · 8 · 16 · 32 respuestas aceptadas.

**Cómo conseguirlo**

1. Busca proyectos que conozcas bien y que tengan la pestaña **Discussions** activa.
2. Responde en categorías de preguntas y respuestas, que son las que permiten aceptar una respuesta.
3. Incluye un ejemplo que funcione y enlaza la documentación.

**Ten en cuenta**

- Según la comunidad, no cuentan las respuestas a tus propias preguntas.
- Las respuestas en [GitHub Community](https://github.com/orgs/community/discussions) no suman: GitHub [desactivó allí los logros](https://github.com/orgs/community/discussions/106536) por el spam.

**Riesgo:** es el logro con advertencia más explícita. GitHub menciona bloqueos, suspensión y cierre de cuenta para quien publique spam en su comunidad con este fin.

### Starstruck

**Niveles:** 16 · 128 · 512 · 4096 estrellas en un mismo repositorio.

**Cómo conseguirlo**

1. Resuelve un problema concreto, aunque sea pequeño.
2. Explica en las primeras líneas del README qué hace y cómo se usa.
3. Añade una captura o un ejemplo.
4. Compártelo donde esté la gente a la que le sirve.

**Ten en cuenta**

- Las estrellas de varios repositorios no se suman entre sí.
- El repositorio debe haberlo creado tu cuenta.

**Riesgo:** comprar o intercambiar estrellas. Las políticas de GitHub prohíben el abuso de rankings y los mercados secundarios de actividad no auténtica. Además, un [estudio sobre estrellas falsas](https://arxiv.org/abs/2412.13459) concluye que su efecto promocional dura menos de dos meses y después perjudica.

### Quickdraw

**Niveles:** no tiene. Se consigue una vez.

**Cómo conseguirlo:** cierra un issue o un pull request como mucho 5 minutos después de abrirlo. Suele llegar solo: abres algo por error, ves que está duplicado y lo cierras.

**Riesgo:** abrir issues falsos en proyectos ajenos. Cada uno envía notificaciones a quienes los mantienen.

### YOLO

**Niveles:** no tiene. Se consigue una vez.

**Cómo conseguirlo:** fusiona un pull request tuyo sin que nadie lo haya revisado. Es lo normal si trabajas en solitario y usas pull requests en tus propios repositorios.

**Ten en cuenta:** al principio parecía necesario asignar a alguien como revisor. Según la comunidad, [dejó de hacer falta en 2022](https://github.com/Schweinepriester/github-profile-achievements/discussions/6).

**Riesgo:** saltarte la revisión en un proyecto compartido o quitar la protección de una rama. Un fallo en producción cuesta más que una insignia.

### Public Sponsor

**Niveles:** no tiene. Patrocinar a más gente no lo mejora.

**Cómo conseguirlo**

1. Piensa en qué proyectos usas a menudo. En [Explore GitHub Sponsors](https://github.com/sponsors/explore) puedes ver quién mantiene tus dependencias.
2. Entra en su perfil y pulsa **Sponsor**.
3. Elige un nivel o una cantidad, y si el pago es único o mensual.
4. Decide quién puede ver el patrocinio y confirma.

**Ten en cuenta**

- Necesitas un correo verificado y un método de pago.
- GitHub no documenta un mínimo para el logro. En la comunidad [se comenta](https://github.com/Schweinepriester/github-profile-achievements/discussions/628) que basta con 1 USD.
- No está confirmado que un patrocinio privado cuente.

**Riesgo:** el pago **mensual** se renueva hasta que lo canceles. Si solo quieres aportar una vez, elige **One-time**. El logro lo concede GitHub, no la persona patrocinada: desconfía de quien te lo venda.

### Finishing Touch

**Niveles:** 1 · 4 · 16 · 32 pull requests fusionados.

**Cómo conseguirlo:** GitHub lo concede por pull requests que mejoran la calidad de su propia interfaz. En la práctica parece reservado a quienes trabajan en el código de GitHub: en el perfil que revisamos, todos los pull requests que contaban eran inaccesibles.

**Riesgo:** ninguno, pero no es un objetivo realista si no trabajas allí.

## Logros que ya no se pueden conseguir

Si ves uno de estos en un perfil, es auténtico y tiene fecha. Nadie puede conseguirlo hoy, así que cualquier tutorial que lo prometa está desfasado o miente.

| Logro | Qué premiaba | Por qué no está disponible |
| --- | --- | --- |
| **Arctic Code Vault Contributor** | Haber contribuido a repositorios incluidos en el [GitHub Archive Program](https://archiveprogram.github.com/) | La copia de código para el archivo del Ártico se hizo el 2 de febrero de 2020 |
| **Mars 2020 Contributor** | Haber contribuido a repositorios usados por el helicóptero de la misión Mars 2020 | Se concedió en abril de 2021 a quienes ya habían contribuido |
| **Heart On Your Sleeve** | Reaccionar con ❤️ en GitHub | Era un experimento. Reapareció por error el 27 de marzo de 2026 y GitHub [confirmó que ya no está disponible](https://github.com/orgs/community/discussions/190842) |
| **Open Sourcerer** | Pull requests fusionados en varios repositorios públicos | Igual que el anterior: experimento retirado |

La comunidad documentó niveles para los dos experimentales: 16 y 128 reacciones para Heart On Your Sleeve (se desconoce el oro), y 8, 16 y 64 pull requests para Open Sourcerer.

También existen tres logros internos para el personal de GitHub: **Proxima Pioneer**, **Proxima Staffshipper** y **Proxima Staffuser**.

## Riesgos y advertencias

| Práctica | Qué puede pasar |
| --- | --- |
| Comprar, vender o intercambiar estrellas | Las [políticas de uso](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies) prohíben el abuso de rankings y los mercados de actividad no auténtica. GitHub puede retirar contenido, suspender la cuenta o cerrarla |
| Publicar spam en GitHub Community | [Contenido eliminado, bloqueo, suspensión o cierre de la cuenta](https://github.com/orgs/community/discussions/106536) |
| Usar una segunda cuenta para aceptarte respuestas o darte estrellas | Las cuentas falsas están prohibidas por las mismas políticas |
| Dar tu contraseña o un token a un script que "desbloquea" logros | Quien lo controle puede actuar en tu nombre y leer tus repositorios privados |
| Pagar a alguien para que te dé un logro | Pierdes el dinero: solo GitHub los concede |
| Llenar el perfil de repositorios de prueba | Quien revise tu perfil lo verá. Un logro puede enlazar a la actividad con la que lo ganaste |

> [!TIP]
> Los logros son un recuerdo de lo que has hecho, no una prueba de nivel. Un proyecto cuidado dice más de ti que cualquier insignia.

## Por qué no aparece tu logro

Repasa la lista en orden:

1. **Retraso.** Lo normal es que tarde hasta 24 horas, pero con la [incidencia actual](https://github.com/orgs/community/discussions/203416) pueden ser varios días.
2. **Logros ocultos.** Revisa que **Show Achievements on my profile** esté marcado en tus [ajustes](https://github.com/settings/profile).
3. **Actividad privada.** Solo cuenta si tienes activadas las contribuciones privadas.
4. **Correo sin verificar.** Comprueba con `git config user.email` que el correo de tus commits está en tu cuenta.
5. **Trabajo en un fork.** Tiene que fusionarse en el repositorio original.
6. **Rama equivocada.** Los cambios deben llegar a la rama principal.

Si todo está bien y siguen pasando los días, escribe a [GitHub Support](https://support.github.com/).

**¿Se puede perder un logro?** La [guía publicada en la comunidad de GitHub](https://github.com/orgs/community/discussions/176080) dice que la mayoría son permanentes. Aun así, hay usuarios que cuentan que bajaron de nivel tras borrar o hacer privados los repositorios que contaban. No está confirmado; ante la duda, archívalos en lugar de borrarlos.

## Privacidad y visibilidad

- **Ocultar todos:** en [Settings](https://github.com/settings/profile), dentro de *Profile settings*, desmarca **Show Achievements on my profile** y pulsa **Update preferences**.
- **Ocultar uno:** abre tu perfil, haz clic en el logro y pulsa el icono del ojo. Seguirás viéndolo tú, pero nadie más.
- **Qué ven los demás:** al abrir un logro se muestra la fecha y, a veces, el pull request o issue con el que lo ganaste. Si está en un repositorio al que no tienen acceso, ven *inaccessible*.

Más información en la [documentación oficial](https://docs.github.com/en/account-and-profile/how-tos/contribution-settings/manage-visibility-settings-for-private-contributions-and-achievements).

## Insignias que no son logros

En el perfil también pueden salir **destacados** (*highlights*), que dependen de tu cuenta o de un programa: GitHub Pro, Developer Program Member, Security Bug Bounty Hunter, GitHub Campus Expert y Security Advisory Credit. Algunos, como GitHub Pro, desaparecen cuando termina la suscripción.

## De dónde salen los datos

GitHub no mantiene una página oficial con todos los criterios. Por eso indicamos cuánto te puedes fiar de cada dato:

| Fiabilidad | Qué incluye | Fuente |
| --- | --- | --- |
| **Alta** | Qué premia cada logro, niveles de Pull Shark, Galaxy Brain, Starstruck y Finishing Touch, límite de 5 minutos de Quickdraw | Texto que GitHub muestra al abrir el logro en perfiles públicos |
| **Alta** | Logros experimentales retirados, retrasos, sanciones por spam | Avisos del equipo de GitHub en su comunidad |
| **Media** | Niveles de Pair Extraordinaire, causas por las que no aparece un logro | [Guía de la comunidad de GitHub](https://github.com/orgs/community/discussions/176080) y [github-profile-achievements](https://github.com/Schweinepriester/github-profile-achievements) |
| **Baja** | Mínimo de 1 USD, patrocinios privados, pull requests en repositorios propios, pérdida de niveles | Testimonios de usuarios |

## Colaborar

¿Hay un dato desactualizado o falta un logro? Abre un issue o un pull request con un enlace que lo demuestre, como un perfil público, la documentación o un anuncio de GitHub.

La guía está en cuatro archivos: `README.md` y `docs/index.html` en español, `README.en.md` y `docs/en/index.html` en inglés. Si cambias un dato, actualiza los cuatro. Si solo dominas uno de los idiomas, dilo en el pull request y traducimos el resto.

<!-- Descomentar cuando GitHub apruebe la cuenta en GitHub Sponsors, aquí y en README.en.md.
     En la web, añadir la clase "sponsors" al <body> de docs/index.html y docs/en/index.html.

## Apoyar esta guía

La guía es gratuita y lo seguirá siendo. Si te ha servido, puedes [apoyarla en GitHub Sponsors](https://github.com/sponsors/Dangalcan) para que siga al día. Si solo vas a patrocinar un proyecto, elige primero el que más uses.

-->

## Licencia

[MIT](LICENSE). Proyecto independiente, sin relación con GitHub. Los nombres de los logros y GitHub son marcas de sus propietarios. Las ilustraciones de la web son originales.
