# Figma + IA + desarrollo nativo

- **Proyecto** · FocusLab, Mobile AI Engineering Lab
- **Fecha** · 30 de noviembre de 2026
- **Estado** · Captura de una pantalla Android en Figma Starter verificada. Piloto Design to Code pendiente.

## 1. Objetivo

Explorar cómo integrar Figma, MCP y agentes de programación en un flujo de desarrollo móvil nativo, manteniendo Jetpack Compose y SwiftUI, el sistema visual existente y la revisión humana. Evaluar la viabilidad con Figma Starter antes de asumir costes adicionales.

## 2. Herramientas y referencias

- Codex y servidor MCP de Figma.
- Figma Starter y `generate_figma_design` (Code to Canvas).
- Android Studio, emulador Android y Jetpack Compose.
- HTML/CSS como representación visual intermedia, preparada en un directorio temporal externo al repositorio.
- [Sistema visual **Calm precision**](focuslab-design-system.md) de FocusLab, con sus colores semánticos, tipografía, espaciados, componentes y estados.

## 3. Trabajo realizado

1. Conexión y autenticación de Figma MCP desde Codex.
2. Comparación de los 32 valores sRGB de los 16 roles semánticos en claro y oscuro con las constantes y equivalencias de la paleta de Android y los assets de iOS.
3. Evaluación de las restricciones de Starter y selección de Code to Canvas como alternativa a la escritura directa en el lienzo mediante MCP.
4. Reconstrucción en HTML/CSS de `IdleFocusScreenPreview` en tema claro, con un frame de 411 × 891 y el código nativo y el sistema visual como referencia. El HTML se comparó con el render del emulador antes de la captura.
5. Publicación temporal del HTML en un servidor accesible solo desde la máquina local. Se usó el script oficial de Figma y `generate_figma_design` para capturar el frame en un borrador de Figma Design. El servidor se detuvo tras completar la captura.
6. Inspección de la jerarquía de capas y del render importado en Figma.

**Flujo verificado para el piloto** · Código nativo y sistema visual → HTML/CSS temporal → Code to Canvas → frame editable en Figma → revisión visual y estructural.

## 4. Resultados y evidencias

| Comprobación | Resultado |
| --- | --- |
| Pantalla importada | Android · Idle · Claro. Frame de 411 × 891 en Figma, según las dimensiones lógicas de la preview objetivo |
| Referencia nativa | Emulador API 31 de 1080 × 2400 px, 420 dpi (2,625×) y escala de texto 1,0. Android reportó 411 × 842 dp para la configuración de la app |
| Texto | Ocho capas de texto Roboto verificadas |
| Controles | Chips, botón Start, tarjeta y anillo en nodos independientes |
| Iconos | Capas independientes, exportables como SVG |
| Fidelidad visual | La comparación cualitativa mantuvo la jerarquía, la paleta y la disposición general. La importación omitió el borde sutil de la tarjeta |
| Coste | Sin contratación adicional ni consumo de créditos de Figma AI |
| Repositorio durante el piloto | El HTML y las capturas se mantuvieron fuera del repositorio |

- [Archivo de Figma: FocusLab — Native Design Lab](https://www.figma.com/design/19lqjhdo92HQCRxlCk2uFs?node-id=1-2)
- [Repositorio FocusLab](https://github.com/albertoBailac/mobile-ai-engineering-lab) · referencia analizada: `6540a18`.
- [Documentación oficial: Code to Canvas](https://developers.figma.com/docs/figma-mcp-server/code-to-canvas/)

## 5. Limitaciones detectadas

- Compose Preview devolvió `Render problem`. Se utilizó el emulador, con un área útil distinta de la dimensión objetivo; no existe validación píxel a píxel.
- El borde sutil de la tarjeta, representado con CSS `outline`, no se conservó en la importación.
- La edición de los trazados internos de los iconos queda pendiente de verificar en Figma.
- Las capas importadas no quedaron vinculadas automáticamente a tokens, variantes ni componentes reutilizables.
- El piloto cubre una pantalla Android en estado idle y tema claro. La captura de una representación de SwiftUI y el recorrido inverso Design to Code quedan pendientes.

## 6. Aprendizajes y aplicación profesional

MCP permite incorporar contexto de diseño a los agentes de programación. El uso de HTML como puente permite trasladar una aproximación de una pantalla nativa a capas editables sin introducir dependencias web en la aplicación. La importación no sustituye un sistema de diseño bien mantenido ni garantiza fidelidad visual o accesibilidad.

Los requisitos definen el comportamiento. El sistema visual y los diseños aprobados guían la intención visual. Las aplicaciones nativas y sus pruebas aportan la evidencia final de implementación. Cualquier cambio que vuelva desde Figma debe seguir la [arquitectura](../architecture.md) y el [flujo de desarrollo asistido por IA](../ai-assisted-development.md), con los controles y las convenciones de cada plataforma.

## 7. Próximos pasos

- [ ] Corregir el borde con CSS `border` y verificar los trazados de los iconos.
- [ ] Ampliar a otros estados Android y al tema oscuro; validar tamaños y accesibilidad.
- [ ] Crear fundamentos, estilos y componentes reutilizables en Figma y probar una pantalla SwiftUI.
- [ ] Ejecutar un piloto Design to Code: modificar un elemento en Figma y trasladarlo a Compose y SwiftUI con tests y revisión visual.
- [ ] Validar la integración con Claude Code y formalizar una Skill reutilizable cuando el proceso esté consolidado.

## 8. Conclusión

La captura de una pantalla de FocusLab confirma que **Code to Design es viable para este piloto Android con Figma Starter**. La prueba deja un frame editable y las limitaciones de captura documentadas para el futuro ejercicio Design to Code.
