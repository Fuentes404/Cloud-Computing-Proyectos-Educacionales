# Alta disponibilidad con ALB en AWS Academy: PanExpress

**Escenario:** PanExpress, una panadería online
**Región:** us-east-1 (Norte de Virginia)
**Servicios:** VPC, Subredes, Internet Gateway, Security Groups, EC2, Target Group, Application Load Balancer
**Herramientas:** Consola de AWS, MobaXterm (SSH), nginx

---

## 1. Contexto

PanExpress es una panadería online que funciona con **un solo servidor EC2**. El viernes lanza la promoción "pan gratis en tu primera compra" y espera mucho tráfico. Hay dos problemas:

1. **Punto único de falla:** si el servidor se cae, la tienda se cae.
2. **Saturación:** si llegan muchos clientes a la vez, un solo servidor no alcanza.

**Solución:** dos servidores web repartidos en **dos zonas de disponibilidad** (`us-east-1a` y `us-east-1b`), con un único punto de entrada (Application Load Balancer) que reparte el tráfico entre ellos y deja de enviarlo a un servidor que falle.

> **Nota:** en este laboratorio los servidores están en **subredes públicas** para simplificar. En producción irían en subredes privadas con un NAT Gateway, y solo el ALB sería público.

---

## 2. Estructura del repositorio

```
panexpress-alb/
├── README.md
└── images/
    ├── 00-Inicio de laboratorio.png
    ├── 01-Creacion de la VPC.png
    ├── 02-Detalles de la VPC.png
    ├── 03-Mapa de recursos de la VPC.png
    ├── 04-Grupo de seguridad.png
    ├── 05-Instancia Servidor 1.png
    ├── 06-Instancia Servidor 2.png
    ├── 07-Conexion SSH Servidor 1.png
    ├── 08-nginx activo Servidor 1.png
    ├── 09-Conexion SSH Servidor 2.png
    ├── 10-nginx activo Servidor 2.png
    ├── 11-Personalizacion Servidor 1.png
    ├── 12-Personalizacion Servidor 2.png
    ├── 13-Grupo de destino.png
    ├── 14-Destinos registrados.png
    ├── 15-Balanceador activo.png
    ├── 16-Agente de escucha.png
    ├── 17-Mapa del balanceador.png
    ├── 18-Prueba Servidor 2.png
    └── 19-Prueba Servidor 1.png
```

Las capturas están numeradas en el orden en que se ejecutó el laboratorio.

---

## 3. Arquitectura

```
                  Internet
                     |
             [ Internet Gateway ]
                     |
        [ ALB: LoadBalance-PanExpress (HTTP:80) ]
              /               \
   Subred pública (1a)     Subred pública (1b)
   [ Servidor-1-PanExpress ] [ Servidor-2-PanExpress ]
            \                   /
        [ Target Group: TargetGroup-PanExpress ]
```

---

## 4. Componentes y valores

| Componente | Valor | Para qué sirve |
|---|---|---|
| Región | us-east-1 | Donde vive todo |
| VPC | `PanExpress-Laboratorio-vpc`, 10.0.0.0/16 | Red aislada |
| Subredes públicas | 2, una en `us-east-1a` y otra en `us-east-1b` | Una por servidor |
| Internet Gateway | Adjunto a la VPC | Entrada/salida a internet |
| Tabla de rutas | `PanExpress-Laboratorio-rtb-public` | Hace públicas a las subredes |
| Security Group | `SecurityGroup-PanExpress`: SSH 22 desde mi IP, HTTP 80 | Protege las instancias |
| Instancias EC2 | `Servidor-1-PanExpress` y `Servidor-2-PanExpress`, t3.small | Servidores web |
| Target Group | `TargetGroup-PanExpress`, HTTP:80, health check `/` | Lista lógica de destinos |
| Load Balancer | `LoadBalance-PanExpress`, Application, Internet-facing, IPv4 | Punto único de entrada |

---

## 5. Paso a paso

### Paso 0: Inicio del laboratorio
Se inicia el entorno de AWS Academy y se confirma que la región activa es Norte de Virginia (us-east-1). Desde la barra superior se accede a VPC y EC2.

![Inicio de laboratorio](images/00-Inicio%20de%20laboratorio.png)

### Paso 1: Crear la red con el asistente "VPC y más"
El asistente crea en una sola operación la VPC, las dos subredes públicas, el Internet Gateway adjunto, la tabla de enrutamiento pública y sus asociaciones. Se habilitaron los nombres de host DNS y la resolución de DNS. Todos los pasos terminaron en estado *Correcto*.

![Creación de la VPC](images/01-Creacion%20de%20la%20VPC.png)

### Paso 2: Verificar la VPC
`PanExpress-Laboratorio-vpc` usa el bloque `10.0.0.0/16`, está en estado *Available* y tiene DNS habilitado. El aviso rojo sobre los grupos de reglas del firewall de DNS se debe a restricciones de permisos de AWS Academy y no afecta al laboratorio.

![Detalles de la VPC](images/02-Detalles%20de%20la%20VPC.png)

### Paso 3: Revisar el mapa de recursos
Una VPC con dos subredes públicas (`us-east-1a` y `us-east-1b`), ambas asociadas a `PanExpress-Laboratorio-rtb-public`. Esta distribución en dos zonas es la base que necesita el balanceador.

![Mapa de recursos de la VPC](images/03-Mapa%20de%20recursos%20de%20la%20VPC.png)

### Paso 4: Grupo de seguridad
`SecurityGroup-PanExpress` permite SSH (22) solo desde mi IP, para la administración remota, y HTTP (80) para el servicio web. Las reglas aplican al tráfico de entrada; la salida queda por defecto.

![Grupo de seguridad](images/04-Grupo%20de%20seguridad.png)

### Paso 5: Lanzar las instancias EC2

**Servidor 1:** `t3.small`, subred pública de `us-east-1a`, IPv4 pública asignada automáticamente, IMDSv2 exigido.

![Instancia Servidor 1](images/05-Instancia%20Servidor%201.png)

**Servidor 2:** `t3.small`, subred pública de `us-east-1b`, misma VPC. Junto con el Servidor 1 forma un par repartido en dos zonas: si una falla, la otra sigue sirviendo.

![Instancia Servidor 2](images/06-Instancia%20Servidor%202.png)

### Paso 6: Conexión SSH e instalación de nginx

**Servidor 1.** Conexión desde MobaXterm con usuario `ec2-user` y la clave `.pem`. Se actualizó el sistema con `sudo dnf update -y` (sin actualizaciones pendientes).

![Conexión SSH Servidor 1](images/07-Conexion%20SSH%20Servidor%201.png)

Se instaló y habilitó nginx:

```bash
sudo dnf install -y nginx
sudo systemctl enable --now nginx
sudo systemctl status nginx
```

El estado `active (running)` y `syntax is ok` confirman que quedó operativo.

![nginx activo Servidor 1](images/08-nginx%20activo%20Servidor%201.png)

**Servidor 2.** Mismo procedimiento en `us-east-1b`. El prompt del servidor permite distinguirlo del primero.

![Conexión SSH Servidor 2](images/09-Conexion%20SSH%20Servidor%202.png)

nginx queda instalado, habilitado y `active (running)`. En la captura se ven dos errores de tipeo (`sistemctl` y `systemctl nginx` sin el verbo `status`), corregidos al leer el mensaje de error.

![nginx activo Servidor 2](images/10-nginx%20activo%20Servidor%202.png)

### Paso 7: Diferenciar los servidores

**Servidor 1:**

```bash
echo "Servidor 1 - PanExpress" | sudo tee /usr/share/nginx/html/index.html
curl localhost
```

![Personalización Servidor 1](images/11-Personalizacion%20Servidor%201.png)

**Servidor 2:** mismo procedimiento con el texto "Servidor 2 - PanExpress". Un primer intento guardó el texto en `index.htm` en vez de `index.html`, por lo que nginx siguió sirviendo la página anterior. El `curl localhost` ayudó a detectarlo y, una vez corregido, responde bien.

![Personalización Servidor 2](images/12-Personalizacion%20Servidor%202.png)

### Paso 8: Crear el Target Group
`TargetGroup-PanExpress`: tipo *Instancia*, HTTP:80, dentro de `PanExpress-Laboratorio-vpc`. El health check consulta `/` cada 30 segundos y espera código 200. Un destino pasa a *healthy* tras 5 comprobaciones exitosas y a *unhealthy* tras 2 fallidas.

![Grupo de destino](images/13-Grupo%20de%20destino.png)

Se registraron `Servidor-1-PanExpress` (1a) y `Servidor-2-PanExpress` (1b), ambos por el puerto 80.

![Destinos registrados](images/14-Destinos%20registrados.png)

### Paso 9: Crear el Application Load Balancer
`LoadBalance-PanExpress`: Application Load Balancer, *Internet-facing*, IPv4, estado *Activo*, distribuido en las subredes públicas de `us-east-1a` y `us-east-1b`.

![Balanceador activo](images/15-Balanceador%20activo.png)

El agente de escucha recibe HTTP:80 y lo reenvía a `TargetGroup-PanExpress` con el 100% de las solicitudes. La permanencia (stickiness) está desactivada, así que cada solicitud puede ir a un servidor distinto.

![Agente de escucha](images/16-Agente%20de%20escucha.png)

El mapa del balanceador muestra el recorrido completo: listener HTTP:80, regla predeterminada, grupo de destino y las dos instancias. En la captura los destinos aparecen con *Target registration in progress*, es decir, aún no pasaban los health checks.

![Mapa del balanceador](images/17-Mapa%20del%20balanceador.png)

### Paso 10: Probar el balanceo
Al abrir el DNS del balanceador, la primera respuesta viene del Servidor 2. La advertencia *Inseguro* del navegador aparece porque el listener usa HTTP sin cifrado.

![Prueba Servidor 2](images/18-Prueba%20Servidor%202.png)

Al recargar, responde el Servidor 1. Que la misma URL responda desde servidores distintos demuestra que el ALB reparte las solicitudes entre ambas zonas.

![Prueba Servidor 1](images/19-Prueba%20Servidor%201.png)

---

## 6. Resumen y conclusión

En este laboratorio se construyó la infraestructura para que PanExpress deje de depender de un solo servidor: una VPC con dos subredes públicas en distintas zonas de disponibilidad, dos instancias EC2 con nginx (cada una con una página que la identifica), un Target Group que las agrupa y un Application Load Balancer como único punto de entrada.

**¿Cumple la solución prevista?** Sí, en lo principal. Al abrir el DNS del balanceador y recargar, las respuestas alternan entre "Servidor 1" y "Servidor 2", lo que demuestra que el tráfico se reparte entre ambas zonas. Con esto se resuelve la **saturación** (la carga ya no recae en un único servidor) y se elimina el **punto único de falla** a nivel de arquitectura, ya que hay dos servidores en zonas distintas detrás de un mismo punto de entrada.
