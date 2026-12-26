# Revisión de privacidad y datos sensibles

**Alcance:** revisión del árbol versionado, 93 commits accesibles por las refs locales/remotas disponibles y metadatos básicos de imágenes. No se modificaron ni validaron servicios externos.

## Hallazgos

| # | Severidad | Archivo / ubicación | Hallazgo | Recomendación |
|---|---|---|---|---|
| 1 | Media | `.env:1-3` | Hay identificadores de configuración de EmailJS versionados. No se identificaron como claves privadas; al ser configuración del cliente, podrían permitir uso del servicio si la cuenta no tiene restricciones adecuadas. | Evitar versionar `.env`; comprobar restricciones de dominio, plantilla y cuotas en EmailJS. Si el repositorio ya se compartió y se requiere invalidar la configuración, cambiar los identificadores y purgar el archivo del historial Git. |
| 2 | Baja | `src/components/layout/Footer.tsx:59-64` | El sitio publica un teléfono y un correo del negocio. | Confirmar que el titular autorizó su publicación. |
| 3 | Baja | `src/helpers/constants.ts:24-31` | Se publican perfiles sociales, un enlace de WhatsApp y un número asociado al negocio. | Confirmar que los enlaces son vigentes y autorizados. |
| 4 | Baja | `index.html:16-22` | Los metadatos Open Graph/Twitter publican un nombre y enlaces del sitio. | Confirmar que la identificación pública es intencional y autorizada. |
| 5 | Baja | `public/close-up-woman.jpg`, `public/portrait.jpg` | Las imágenes contienen metadatos EXIF con marca de copyright de Freepik. | Verificar la licencia y si corresponde conservar o retirar metadatos antes de redistribuir. |
| 6 | Media | Historial Git, commit `1af8214` | `.env` aparece en el historial; borrarlo del árbol actual no lo elimina de commits anteriores. | Si el repositorio ya se publicó y se desea retirar esa configuración, reescribir el historial y coordinar la actualización de clones. |
| 7 | Baja | Metadatos de commits Git | El historial incluye nombres y correos de contribuyentes, que pueden ser identificables. | Anonimizar solo si la entrega debe omitir la identidad de los autores; hacerlo requiere reescribir el historial. |

## Confirmaciones y límites

- No se encontraron claves privadas, tokens de GitHub, claves AWS, claves Stripe, secretos OAuth ni otros formatos conocidos de credenciales privadas en los commits examinados.
- La clave pública de EmailJS destinada al navegador y los identificadores de servicio/plantilla no se trataron como claves privadas.
- No se encontraron comentarios con credenciales o instrucciones de desarrollo sensibles.
- No se pudo ejecutar un escáner especializado como Gitleaks/TruffleHog ni validar restricciones o configuración de EmailJS. Los datos públicos descritos arriba deben confirmarse con el titular.
