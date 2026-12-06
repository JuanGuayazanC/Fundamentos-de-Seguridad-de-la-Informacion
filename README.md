# Fundamentos de Seguridad de la Información (FDSI)

Agrupa los laboratorios y el proyecto del curso.

## Autor

[JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)  
Escuela Colombiana de Ingeniería Julio Garavito

## Estructura del proyecto

```
Fundamentos-de-Seguridad-de-la-Informacion/
├── Laboratorios/
│   ├── Modelado-de-Amenazas-Registro-Vehiculos-FDSI/
│   ├── Red-Blue-Team-y-AppSec-FDSI/      (incluye el Laboratorio 3 y el Laboratorio 5)
│   ├── Lab4-FDSI/                         (Reverse Engineering CTF)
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
- `Red-Blue-Team-y-AppSec-FDSI` es privado y de trabajo en equipo. Cubre dos laboratorios sobre el mismo tema: el Laboratorio 3 (Red vs Blue) y el Laboratorio 5 (AppSec).
- `Lab4-FDSI` vive en la cuenta de `brloa05` y se enlaza como submódulo: necesitas acceso a ese repositorio para clonarlo.
- `Proyectos/agentguard-core` es el núcleo del proyecto AgentGuard; el frontend y el andimarket están en sus propios repos de la organización `AgentGuard-FDSI`.

## Cómo usar este repositorio

```bash
git clone --recurse-submodules https://github.com/JuanGuayazanC/Fundamentos-de-Seguridad-de-la-Informacion.git
```

Si ya clonaste sin submódulos:

```bash
git submodule update --init --recursive
```
