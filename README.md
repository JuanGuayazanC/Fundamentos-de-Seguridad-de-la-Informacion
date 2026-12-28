# Fundamentos de Seguridad de la Información (FDSI)

Agrupa los laboratorios y el proyecto del curso.

Cada submódulo es un repositorio independiente con su propio historial de commits y README. Para saber cómo aprovechar este repositorio, ver [Cómo usar este repositorio](#cómo-usar-este-repositorio).

## Autor

[JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)  
Escuela Colombiana de Ingeniería Julio Garavito

## Información académica

**Unidad académica:** Decanatura Ingeniería de Sistemas (ISIS)  
**Programa:** Ingeniería de Sistemas  
**Universidad:** Escuela Colombiana de Ingeniería Julio Garavito  

## Estructura del proyecto

```
Fundamentos-de-Seguridad-de-la-Informacion/
├── Laboratorios/
│   ├── Modelado-de-Amenazas-Registro-Vehiculos-FDSI/
│   ├── Red-Blue-Team-y-AppSec-FDSI/
│   ├── Ingenieria-Inversa-CTF-FDSI/
│   ├── Ingenieria-Inversa-Ghidra-FDSI/
│   └── AI-Security-Arena-FDSI/
└── Proyectos/
    └── agentguard-core/
```

## Temas del curso

- Modelado de amenazas (threat modeling) y gestión de riesgos.
- Sistemas de gestión de seguridad de la información (ISMS).
- Criptografía y cifrado simétrico.
- Control de acceso: autenticación, autorización y accounting (AAA).
- Seguridad del software, arquitectura de seguridad y DevSecOps.
- Red Team vs Blue Team, análisis de vulnerabilidades y pruebas de seguridad.
- Ingeniería reversa de binarios (CTF).
- Seguridad de agentes de IA (inyección de prompts y arena de seguridad).

## Cosas a tener en cuenta

- Cada submódulo es un repositorio independiente con su propio historial y README.
- `Red-Blue-Team-y-AppSec-FDSI` es un repositorio de trabajo en equipo que cubre dos laboratorios sobre el mismo tema: el Laboratorio 3 (Red vs Blue) y el Laboratorio 5 (AppSec).
- `Proyectos/agentguard-core` es el núcleo del proyecto AgentGuard; el frontend y el andimarket están en sus propios repos de la organización `AgentGuard-FDSI`.

## Profesores

- Tatiana Marcela Gómez Sarmiento
- Fabián Eduardo Sierra Sánchez

## Herramientas

- **Ghidra** y **GDB** — ingeniería inversa de ejecutables y retos CTF.
- **DFD y STRIDE** — modelado de amenazas.
- **Python** y **Shell** — simuladores, ataques y scripts de los laboratorios.
- **LaTeX** — informes de los laboratorios.

## Cómo usar este repositorio

Este repositorio no contiene código directamente: es una colección de repositorios independientes (laboratorios y proyecto), organizados por carpetas. Cada carpeta es un submódulo de git que apunta al repositorio real de esa actividad.

- **Para consultar una actividad puntual**: entra directamente a su carpeta en GitHub (o navega el submódulo) y revisa su propio README.
- **Para tener todo el contenido en tu máquina**:

```bash
git clone --recurse-submodules https://github.com/JuanGuayazanC/Fundamentos-de-Seguridad-de-la-Informacion.git
```

Si ya clonaste el repositorio sin submódulos:

```bash
git submodule update --init --recursive
```
