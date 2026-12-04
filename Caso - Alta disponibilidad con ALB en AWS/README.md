# Análisis Caso : Alta disponibilidad con ALB en AWS Academy

**Escenario:** PanExpress, una panadería online
**Región:** us-east-1
**Servicios:** VPC, Subredes, Internet Gateway, Security Groups, EC2, Target Group, Application Load Balancer
**Herramientas:** Consola de AWS, MobaXterm (SSH), nginx


## 1. Contexto

PanExpress es una panadería online que funciona con **un solo servidor EC2**. El viernes lanza la promoción "pan gratis en tu primera compra" y espera mucho tráfico. Hay dos problemas:

1. **Punto único de falla:** si el servidor se cae, la tienda se cae.
2. **Saturación:** si llegan muchos clientes a la vez, un solo servidor no alcanza.

**Solución:** varios servidores web repartidos en **dos zonas de disponibilidad**, con un único punto de entrada (Application Load Balancer) que reparte el tráfico y deja de enviarlo a un servidor que falle.

> **Nota:** en este laboratorio los servidores van en **subredes públicas** para simplificar y no exponer datos. En producción irían en subredes privadas con un NAT Gateway para salida a internet, y solo el ALB sería público.


## 2. Arquitectura

```
                  Internet
                     |
             [ Internet Gateway ]
                     |
        [ ALB: alb-panexpress (HTTP:80) ]
              /               \
   Subred pública A       Subred pública B
   10.0.1.0/24 (1a)       10.0.2.0/24 (1b)
   [ EC2 Servidor 1 ]     [ EC2 Servidor 2 ]
            \                   /
             [ Target Group: tg-panexpress ]
```

---

## 3. Componentes y valores

| Componente | Valor | Para qué sirve |
|---|---|---|
| Región | us-east-1 | Donde vive todo |
| VPC | `vpc-panexpress`, 10.0.0.0/16 | Red aislada |
| Subred pública A | `subnet-pub-a`, 10.0.1.0/24, us-east-1a | Servidor web 1 |
| Subred pública B | `subnet-pub-b`, 10.0.2.0/24, us-east-1b | Servidor web 2 |
| Internet Gateway | `igw-panexpress` | Salida/entrada a internet |
| Tabla de rutas | `rt-public`, 0.0.0.0/0 → igw | Hace "públicas" a las subredes |
| SG del balanceador | `sg-alb`: HTTP 80 desde 0.0.0.0/0 | Entrada pública al ALB |
| SG de los servidores | `sg-web`: HTTP 80 solo desde `sg-alb`, SSH 22 desde mi IP | Nadie entra directo a los servidores |
| Instancias EC2 | 2 × t3.micro, Amazon Linux 2023, 8 GB gp3 | Servidores web |
| Key pair | `panexpress-key` (.pem) | Acceso SSH desde MobaXterm |
| Target Group | `tg-panexpress`, HTTP:80, health check `/` | Lista lógica de destinos |
| Load Balancer | `alb-panexpress`, Application, internet-facing | Punto único de entrada |

---

## 4. Paso a paso

### Paso 1: Crear la VPC

1. Consola → **VPC** → **Your VPCs** → **Create VPC**.
2. Elegir **VPC only**.
3. Name tag: `vpc-panexpress`
4. IPv4 CIDR: `10.0.0.0/16`
5. **Create VPC**.
6. Seleccionar la VPC → **Actions** → **Edit VPC settings** → activar **Enable DNS hostnames** → Save.

### Paso 2: Crear las subredes públicas

1. **VPC** → **Subnets** → **Create subnet**.
2. Seleccionar `vpc-panexpress`.
3. Subred A:
   - Name: `subnet-pub-a`
   - Availability Zone: `us-east-1a`
   - IPv4 CIDR: `10.0.1.0/24`
4. **Add new subnet** y repetir para la B:
   - Name: `subnet-pub-b`
   - Availability Zone: `us-east-1b`
   - IPv4 CIDR: `10.0.2.0/24`
5. **Create subnet**.
6. Para **cada** subred: seleccionarla → **Actions** → **Edit subnet settings** → activar **Enable auto-assign public IPv4 address** → Save.

### Paso 3: Internet Gateway

1. **VPC** → **Internet gateways** → **Create internet gateway**.
2. Name: `igw-panexpress` → Create.
3. **Actions** → **Attach to VPC** → seleccionar `vpc-panexpress` → Attach.

### Paso 4: Tabla de rutas pública

1. **VPC** → **Route tables** → **Create route table**.
2. Name: `rt-public`, VPC: `vpc-panexpress` → Create.
3. Pestaña **Routes** → **Edit routes** → **Add route**:
   - Destination: `0.0.0.0/0`
   - Target: Internet Gateway → `igw-panexpress`
4. Pestaña **Subnet associations** → **Edit subnet associations** → marcar `subnet-pub-a` y `subnet-pub-b` → Save.

> **Aprendizaje:** una subred es "pública" solo si su tabla de rutas tiene una ruta `0.0.0.0/0` hacia un Internet Gateway.

### Paso 5: Grupos de seguridad

Orden importante: primero `sg-alb`, luego `sg-web` (porque referencia al primero).

**5.1 `sg-alb`**

1. **EC2** → **Security Groups** → **Create security group**.
2. Name: `sg-alb`, Description: `Entrada HTTP al balanceador`, VPC: `vpc-panexpress`.
3. Inbound rules:
   - Type: HTTP, Port 80, Source: `0.0.0.0/0`
4. Outbound: dejar por defecto.
5. Create.

**5.2 `sg-web`**

1. Create security group.
2. Name: `sg-web`, Description: `Servidores web PanExpress`, VPC: `vpc-panexpress`.
3. Inbound rules:
   - Type: HTTP, Port 80, Source: **Custom → seleccionar `sg-alb`**
   - Type: SSH, Port 22, Source: **My IP**
4. Create.

> **Aprendizaje:** referenciar un SG como origen (en vez de una IP) permite que solo el balanceador hable con los servidores. Para la bitácora, no publicar la IP personal real.

### Paso 6: Key pair

1. **EC2** → **Key Pairs** → **Create key pair**.
2. Name: `panexpress-key`, Type: RSA, Format: `.pem`.
3. Se descarga el archivo. Guardarlo en un lugar seguro, **fuera del repositorio**.

> Si ya tienes una key pair del laboratorio (por ejemplo `vockey` en AWS Academy), puedes usarla en su lugar.

### Paso 7: Lanzar las 2 instancias EC2

Repetir dos veces, cambiando nombre y subred.

1. **EC2** → **Instances** → **Launch instances**.
2. Name: `web-1` (luego `web-2`).
3. AMI: **Amazon Linux 2023**.
4. Instance type: `t3.micro`.
5. Key pair: `panexpress-key`.
6. **Network settings** → **Edit**:
   - VPC: `vpc-panexpress`
   - Subnet: `subnet-pub-a` para `web-1`, `subnet-pub-b` para `web-2`
   - Auto-assign public IP: **Enable**
   - Select existing security group: `sg-web`
7. Storage: 8 GB, gp3.
8. **Launch instance**.

### Paso 8: Conectarse por SSH e instalar nginx

En MobaXterm: **Session** → **SSH**:

- Remote host: IP pública de la instancia
- Specify username: `ec2-user`
- Advanced SSH settings → Use private key: seleccionar el `.pem`

Una vez dentro, en cada servidor:

```bash
sudo dnf update -y
sudo dnf install -y nginx
sudo systemctl enable --now nginx
sudo systemctl status nginx
```

### Paso 9: Diferenciar los servidores

En `web-1`:

```bash
echo "Servidor 1 - PanExpress" | sudo tee /usr/share/nginx/html/index.html
```

En `web-2`:

```bash
echo "Servidor 2 - PanExpress" | sudo tee /usr/share/nginx/html/index.html
```

Verificar localmente en cada uno:

```bash
curl localhost
```

### Paso 10: Crear el Target Group

1. **EC2** → **Target Groups** → **Create target group**.
2. Target type: **Instances**.
3. Name: `tg-panexpress`.
4. Protocol: HTTP, Port: 80.
5. VPC: `vpc-panexpress`.
6. Health checks:
   - Protocol: HTTP
   - Path: `/`
7. **Next** → seleccionar `web-1` y `web-2` → **Include as pending below**.
8. **Create target group**.

### Paso 11: Crear el Application Load Balancer

1. **EC2** → **Load Balancers** → **Create load balancer** → **Application Load Balancer**.
2. Name: `alb-panexpress`.
3. Scheme: **Internet-facing**. IP address type: IPv4.
4. Network mapping:
   - VPC: `vpc-panexpress`
   - Mappings: marcar `us-east-1a` → `subnet-pub-a` y `us-east-1b` → `subnet-pub-b`
5. Security groups: quitar el default y seleccionar `sg-alb`.
6. Listener: HTTP : 80 → Forward to `tg-panexpress`.
7. **Create load balancer**.

### Paso 12: Probar el balanceo

1. Esperar 1 a 2 minutos a que el ALB pase a **Active** y los targets a **healthy** (Target Groups → `tg-panexpress` → pestaña Targets).
2. Copiar el **DNS name** del ALB y abrirlo en el navegador.
3. Recargar varias veces: debe alternar entre "Servidor 1" y "Servidor 2".

> Si da 503 al inicio, es normal: los health checks aún no pasan.

### Paso 13: Prueba de fallo

1. En `web-1`: `sudo systemctl stop nginx`
2. En el Target Group, esperar a que `web-1` pase a **unhealthy**.
3. Recargar el DNS del ALB: ahora solo responde "Servidor 2".
4. Restaurar: `sudo systemctl start nginx` y verificar que `web-1` vuelve a **healthy**.

**Resultado esperado:** el ALB deja de enviar tráfico al servidor caído sin que el usuario note la falla.

## 5. Limpieza (importante en AWS Academy)

Eliminar en este orden para no gastar créditos:

1. Load Balancer `alb-panexpress`
2. Target Group `tg-panexpress`
3. Instancias `web-1` y `web-2` (Terminate)
4. Security Groups `sg-web` y luego `sg-alb`
5. Internet Gateway (detach y delete), subredes, tabla de rutas y VPC

---

## 6. Aprendizajes

- Un ALB requiere **mínimo 2 subredes en zonas de disponibilidad distintas**.
- Una subred es pública gracias a su ruta hacia un Internet Gateway, no por su nombre.
- Referenciar un Security Group como origen restringe el acceso solo al balanceador.
- Los health checks tardan 1 a 2 minutos en reflejar cambios.
- El Target Group desacopla el balanceador de las instancias concretas.

## 7. Mejoras para producción

- Servidores en **subredes privadas** con **NAT Gateway** para salida a internet.
- Solo el ALB en subredes públicas.
- **Auto Scaling Group** en lugar de instancias manuales.
- **HTTPS** con certificado de ACM en el listener 443.
- SSH restringido o reemplazado por **Session Manager**.
- Automatizar la instalación con **User Data** o infraestructura como código.

## 8. Seguridad de este repositorio

- **Nunca** subir el archivo `.pem`. Agregar `*.pem` al `.gitignore`.
- Ocultar en capturas: ID de cuenta AWS, IPs públicas, tu IP personal y el DNS del balanceador.
- No documentar SSH abierto a `0.0.0.0/0`; si ocurre en pruebas, mencionarlo como mala práctica.
