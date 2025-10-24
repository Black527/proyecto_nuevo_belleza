# Diagrama C4 - Plataforma de Belleza y Membresía

Este directorio contiene los diagramas PlantUML para los niveles C1 (Contexto), C2 (Contenedores) y C3 (Componentes).

Archivos:
- `c1_context.puml` - Diagrama de Contexto (C1)
- `c2_containers.puml` - Diagrama de Contenedores (C2)
- `c3_components.puml` - Diagrama de Componentes (C3)

Renderizado local (usando plantuml.jar):

1. Instala Java (OpenJDK) y verifica:

```powershell
java -version
```

2. Descarga `plantuml.jar` desde https://plantuml.com/es/download y colócalo en `C:\tools\plantuml\plantuml.jar` (o donde prefieras).

3. Desde este directorio ejecuta (PowerShell):

```powershell
java -jar C:\tools\plantuml\plantuml.jar .\c1_context.puml
java -jar C:\tools\plantuml\plantuml.jar .\c2_containers.puml
java -jar C:\tools\plantuml\plantuml.jar .\c3_components.puml
```

Esto generará archivos PNG (o SVG) junto a cada `.puml`.

Alternativa: usar la extensión PlantUML en VSCode y abrir los `.puml` para previsualizar.

Resumen rápido:
- C1 muestra las relaciones entre Cliente Miembro, Profesional Emprendedora, la Plataforma y sistemas externos (Pagos, Notificaciones).
- C2 descompone la Plataforma en Aplicación Móvil, Aplicación Web, API Central, Base de Datos, Almacén de Archivos y sistemas externos.
- C3 hace zoom en la API Central y muestra los módulos: Autenticación, Membresía, Reservas, Perfiles, Comisiones y Notificaciones.
