# Requisitos: Farmacias Catracha (empresa ficticia)

## Problema
12 sucursales controlan el inventario con Excel y un servidor local.
Si falla la oficina central, no pueden consultar existencias.

## Roles
- Administrador: gestiona usuarios, sucursales y productos.
- Bodega: registra entradas, lotes y traslados.
- Sucursal: consulta existencias y registra salidas de su tienda.

## Datos
Sucursales, productos, lotes, existencias, movimientos y usuarios.

## Funciones
- Consultar y actualizar inventario por sucursal.
- Alertar cuando un producto baje de su stock mínimo.
- Alertar productos que vencen en 60 días o menos.

## Requisitos no funcionales
- Disponibilidad: 99.9 %
- RTO: 4 horas
- RPO: 1 hora
- Base de datos sin acceso público
- Presupuesto de producción: 150 USD al mes
