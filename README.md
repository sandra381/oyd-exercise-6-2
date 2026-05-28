# Ejercicio 6.2 — ALB con Listener y Target Group

Este proyecto implementa un Application Load Balancer (ALB) utilizando Terraform en AWS para la empresa ficticia MediaStream.

La infraestructura base ya existente fue creada desde el directorio `setup/`, incluyendo:

* VPC
* Subredes públicas
* Internet Gateway
* EC2 Instance

Sobre esa infraestructura se creó una capa de balanceo utilizando un ALB.

---

## Tecnologías Utilizadas

* Terraform >= 1.8
* AWS Provider ~> 5.0
* AWS Application Load Balancer (ALB)
* AWS EC2
* AWS VPC Networking

---

## Estructura del Repositorio

```text id="f7pxh9"
oyd-exercise-6-2/
├── provider.tf
├── variables.tf
├── data.tf
├── main.tf
├── outputs.tf
├── terraform.tfvars
├── README.md
├── setup/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
└── evidence/
    ├── state-list.txt
    └── outputs.txt
    └── evidence_output.png
```

---

## Recursos Implementados

### Infraestructura Base (setup/)

* VPC
* Public Subnets
* Internet Gateway
* Route Table
* EC2 Instance
* Security Group para EC2

### Infraestructura ALB (root workspace)

* Data Sources
* Security Group para el ALB
* Application Load Balancer
* Target Group
* Listener HTTP
* Target Group Attachment

---

## Variables Configuradas

| Variable      | Descripción                 |
| ------------- | --------------------------- |
| region        | Región de AWS               |
| vpc_name      | Nombre de la VPC            |
| instance_name | Nombre de la instancia EC2  |
| listener_port | Puerto del listener del ALB |
| environment   | Entorno de despliegue       |

---

## Outputs

El despliegue generó los siguientes outputs:

* alb_dns_name
* alb_arn
* target_group_arn

---

## Evidencia

### terraform output
![Evidencia del terraform output](evidence/evidence_output.png)
[Evidencia del terraform output](evidence/outputs.txt)
### terraform state list

```text id="iuhv9h"
data.aws_instance.api
data.aws_subnets.public
data.aws_vpc.main
aws_lb.main
aws_lb_listener.main
aws_lb_target_group.main
aws_lb_target_group_attachment.main
aws_security_group.alb_sg
```
[Evidencia del terraform state list](evidence/state-list.txt)

---

## Comandos Utilizados

```bash id="0u9v4v"
cd setup

terraform init

terraform apply -auto-approve

cd ..

terraform init

terraform apply -var-file=terraform.tfvars

terraform state list

terraform output
```

---

## Verificación

El ALB fue probado utilizando el valor de `alb_dns_name` en el navegador, confirmando que el tráfico HTTP es redirigido correctamente hacia la instancia EC2 registrada en el Target Group.

![Evidencia del ALB](evidence/evidence_alb_dns_name.png)

---
