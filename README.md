# Last Z Alliance Hub — MVP inicial

Prototipo estático para una alianza de Last Z: Survival Shooter.

## Incluye
- Dashboard general.
- Rankings por poder y puntos Versus.
- Directorio de miembros.
- Secciones de eventos, inteligencia y temporadas.
- Alta manual e importación CSV.
- Exportación CSV y copia JSON.
- Persistencia local en el navegador mediante `localStorage`.

## Ejecutar
Abre `index.html` en un navegador o publica el contenido en GitHub Pages.

## CSV de miembros
Cabecera obligatoria:
`name,hq,power,duel,status`

Ejemplo:
`JugadorEjemplo,30,10000000,250000,Activo`

## Limitaciones importantes
Esta es una primera versión local. El modo Administración NO tiene autenticación real: ocultar la sección en el navegador no protege los datos. Los cambios se guardan únicamente en el navegador del administrador y no se sincronizan con los visitantes.

Para cumplir el requisito de portal público + administración privada se necesita una segunda fase con backend (por ejemplo Supabase/Firebase), autenticación, roles R4/R5, base de datos compartida y reglas de acceso. GitHub Pages por sí solo sirve el portal público, pero no protege una consola administrativa ni almacena datos compartidos de forma segura.

No existe integración automática con Last Z ni se presupone una API oficial. Solo deben importarse datos obtenidos legítimamente y revisados por los administradores.

La temporada aparece como “Transición” de forma configurable. No se incluyen objetivos, recompensas ni mecánicas de temporadas no verificadas.
