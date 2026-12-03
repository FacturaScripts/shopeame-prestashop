# 0010. La documentación de usuario y del protocolo vive en el plugin Shopeame

- **Fecha**: 03/12/2026
- **Aprobada por**: el usuario («Sí, aplícala», tras la propuesta de centralizar la documentación en la ficha del plugin
  Shopeame de facturascripts.com).

## Contexto

La documentación de uso de el módulo de PrestaShop estaba aquí, y el plugin Shopeame de FacturaScripts tenía su propia página corta
sobre PrestaShop, con los mismos pasos. El usuario entra a facturascripts.com por la ficha de Shopeame: ni este repositorio
tiene ficha en la forja (se distribuye desde GitHub), ni conviene que salte a otro sitio ni que haya dos copias.

## Decisión

- Las páginas de `Doc/User` de PrestaShop y las de `Doc/Dev` sobre el endpoint de vinculación y los eventos se movieron al
  plugin Shopeame (`facturascripts/Plugins/Shopeame/Doc`), colgando de la página «Conecta tu tienda PrestaShop» de su ficha.
- Aquí se queda `Doc/Context` y la guía de desarrollo y publicación (`Doc/Dev`), que habla de releases de GitHub y no es
  para el usuario; esa guía no se publica en la forja, así que desapareció `Doc/forja.json`.

## Consecuencias

- Al cambiar el módulo de PrestaShop hay que actualizar sus páginas en el otro repositorio, en el mismo trabajo (lo dice `AGENTS.md`).
- Los enlaces entre la guía de desarrollo de aquí y las páginas movidas son URL de GitHub del plugin Shopeame.
