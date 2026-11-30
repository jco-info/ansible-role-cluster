# Rol cluster

Despliega un cluster de 4 nodos Ubuntu: LDAP, NFS + autofs, Slurm y
Environment Modules.

## Que hace
- controller: NAT, servidor LDAP, servidor NFS (/home), munge, slurmctld, modules.
- worker: cliente LDAP, autofs (NFS /home), munge, slurmd, modules.
- Todos: cliente LDAP (nslcd), /etc/hosts, chrony, environment-modules.

## Requisitos
Ubuntu 22.04/24.04, Ansible >= 2.14, colecciones ansible.posix y community.general,
python3-passlib en el nodo de control, acceso SSH por clave y sudo sin contrasena.

## Instalacion desde Galaxy
Crea un fichero `requirements.yml`:

    roles:
      - name: cluster
        src: jco-info.cluster

E instalalo con:

    ansible-galaxy role install -r requirements.yml -p roles

## Variables (defaults/main.yml)
| Variable | Por defecto | Descripcion |
|---|---|---|
| cluster_role | worker | controller o worker (se define en el inventario) |
| cluster_controller | compute-0-0 | nombre del nodo controlador |
| cluster_network | 172.16.0.0/16 | red interna del cluster |
| ldap_domain | cuerda.local | dominio LDAP |
| ldap_admin_password | alumno | contrasena admin LDAP (usar ansible-vault) |
| ldap_users | 2 usuarios | usuarios a crear (uid, uidNumber, cn, sn, password) |
| nfs_export_path | /home | directorio exportado |
| slurm_node_cpus | 1 | CPUs por nodo en slurm.conf (poner nproc) |

## Inventario de ejemplo
    [controller]
    compute-0-0 ansible_host=172.16.0.10 ansible_connection=local
    [workers]
    compute-0-1 ansible_host=172.16.0.11
    compute-0-2 ansible_host=172.16.0.12
    compute-0-3 ansible_host=172.16.0.13
    [cluster:children]
    controller
    workers
    [controller:vars]
    cluster_role=controller
    [workers:vars]
    cluster_role=worker
    [cluster:vars]
    cluster_controller=compute-0-0

## Playbook
    - hosts: controller
      become: true
      roles: [cluster]
    - hosts: workers
      become: true
      roles: [cluster]

## Contrasenas con ansible-vault (opcional)
Cifrar la contrasena de LDAP:

    ansible-vault encrypt_string 'micontrasena' --name ldap_admin_password

Pega el resultado en `group_vars/all.yml` y ejecuta el playbook con:

    ansible-playbook site.yml --ask-vault-pass

## Tags
common, gateway, ldap, nfs, autofs, munge, slurm, modules

## Licencia
MIT
