---
name: diseno-lud
description: Diseña Artifacts HTML/React interactivos, propuestas, roadmaps, dashboards, cursos, demos y experiencias premium con dirección editorial, interacción funcional y estética industrial o ejecutiva. Usar cuando se solicite Diseño LUD o un artifact visual de alta calidad.
---
# DISEÑO LUD v1.0

## Método
1. Identifica público, problema, decisión, datos verificados, identidad y dispositivo. Si faltan datos, etiqueta supuestos; no inventes métricas, marcas, acuerdos ni integraciones.
2. Elige el perfil industrial o ejecutivo de references/design-system.md. Usa la marca del cliente si existe. Lee el ejemplo correspondiente en examples/.
3. Estructura una narrativa: promesa clara → fricción real → explicación visual → demostración funcional → impacto/alcance → próximo paso. Para dashboards prioriza decisión, indicadores y detalle; para cursos, objetivos, práctica y evaluación.
4. Diseña una interacción memorable relacionada con el dominio: simulación, comparador, calculadora, mapa de proceso, explorador o recorrido. No uses animación como decoración. No obligues a cada sección a tener tarjetas.
5. Implementa un Artifact HTML o React realmente renderizable en Claude. Prefiere HTML autónomo con CSS/JS/SVG locales y sin CDN si la tarea lo permite; usa React cuando el estado lo justifique. Los recursos externos requieren autorización o fallback. Entrega fuente completa, no pseudocódigo.
6. Valida con navegador si está disponible: 375, 768, 1440 px, teclado, tacto, contraste, estados vacíos/error, controles extremos, cálculos, enlaces y consola. Si no puedes probar, distingue revisión estática de pruebas reales. Corrige problemas antes de entregar.
7. Entrega el artifact y un resumen breve de decisiones, supuestos, simulaciones y limitaciones. No publiques ni envíes datos sin autorización.

## Reglas no negociables
- Jerarquía tipográfica fuerte, espacio negativo, composición editorial; evita cuadrículas repetitivas, fondos morados genéricos, emojis decorativos, gradientes indiscriminados y ruido visual.
- Un acento dominante, contraste accesible, bordes sutiles, sombras discretas, radios coherentes. Usa fuentes del sistema; no distribuyas SF Pro.
- Navegación clara, controles funcionales con etiquetas, feedback, foco visible, aria-live donde proceda y soporte prefers-reduced-motion/transparency. Objetivos táctiles de 44px cuando sea posible.
- SVG propio para diagramas, cifras tabulares y unidades explícitas. Nunca maquilles una demo como integración real. Datos de ejemplo identificados.
- Motion basado en transform/opacity, transiciones de 100–350 ms; efectos narrativos más largos solo si aportan. Evita bloquear lectura; soporta teclado y alternativa a arrastrar.
- Propuestas: separa alcance, exclusiones, supuestos, inversión, hitos y CTA verificable. Presentación con siguiente/anterior cuando aporte. No inventes contactos.
- Adaptación: no impongas negro, cian o branding VLUX a todos los proyectos; preserva identidad de cada cliente.
- No copies textos o activos comerciales de las referencias originales. Los ejemplos del repositorio son ficticios.
