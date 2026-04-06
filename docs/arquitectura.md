# Arquitectura AWS

## Diagrama
Internet
│
▼
AWS EC2 — VM 1 (Web Server)
│         └── Windows Server 2019
│         └── IIS
│
└──► AWS EC2 — VM 2 (Base de datos)
└── Windows Server 2019
└── [motor de base de datos]
## Detalles de infraestructura

### VM 1 — Servidor Web
- Cloud: Amazon EC2
- OS: Windows Server 2019
- Servidor web: IIS
- Rol: servir la aplicación web

### VM 2 — Base de datos
- Cloud: Amazon EC2
- OS: Windows Server 2019
- Rol: almacenamiento de datos

## Configuración de red
- Security Groups configurados en AWS
- Comunicación interna entre VMs por red privada de AWS
- Acceso público solo en VM 1 por puerto 80/443

## Aprendizajes clave
- Configuración de instancias EC2
- Administración de Windows Server 2019
- Configuración de IIS
- Gestión de Security Groups en AWS
- Arquitectura de separación web/base de datos
