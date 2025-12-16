
Este ejercicio lo vamos a realizar en un Ubuntu Server.

En este caso he puesto dos opciones, una para poner IP dinámica en caso de que no funcione la estática o quieras volver de estática a dinámica y luego la configuración para poder poner la IP estática.

Para crear el archivo he usado:

```
	sudo nano ipcamnet.sh
```

Y ahora tendríamos que copiar tal cual esta configuración:

```bash

#!/bin/bash

NETPLAN_FILE="/etc/netplan/00-installer-config.yaml"
INTERFACE=$(ip -o link show | awk -F': ' '{print $2}' | grep -v lo | head -n 1)

function ip_dinamica() {

cat > $NETPLAN_FILE <<EOF

network:
  version: 2
  renderer: networkd
  ethernets:
    $INTERFACE:
      dhcp4: true
EOF

netplan apply
}

function ip_estatica() {
read -p "Introduce la IP: " IP
read -p "Introduce la puerta de enlace: " GW
read -p "Introduce el DNS: " DNS

cat > $NETPLAN_FILE <<EOF

network:
  version: 2
  renderer: networkd
  ethernets:
    2
    $INTERFACE:
      dhcp4: false
      addresses:
        - $IP
      gateway4: $GW
      nameservers:
        addresses: [$DNS]
EOF

netplan apply
}

while true; do
  clear
  echo "=====CONFIGURACIÓN RED====="
  echo "1) Configurar IP dinámica"
  echo "2) Configurar IP estática"
  echo "3) Salir"
  read -p "Selecciona una opción: " OPCION

  case $OPCION in
  1) ip_dinamica; echo "IP dinámica aplicada"; sleep 2 ;;
  2) ip_estatica; echo "IP estática aplicada"; sleep 2 ;;
  3) exit 0 ;;
  *) echo "Opción no válida"; sleep 2 ;;
esac
done

```

Una vez lo que tengamos creado y guardado, acabamos la configuración del archivo poniendo este comando para darle permisos de ejecución:

```
	sudo chmod +x ipcamnet.sh
```

Y para ejecutarlo por último sería con:

```
	sudo ./ipcamnet.sh
```

Y con eso lo tendríamos listo para comprobar que los cambios se han hecho una vez lo hayamos usado lo podemos consultar con:

```
	sudo nano /etc/netplan/00-installer-config.ymal
```

Podremos ver si se ha aplicado la configuración.

PD: Suele dar "Warnings" pero no afecta en los cambios.