=============================================================================
 TEMPLATE INVENTORY FOR MYSQL ANSIBLE PROJECT  (repo: ansible_mysql)
=============================================================================
 Based on : inventories/hr/fat2_azure  (MySQL 8.0.36, RHEL 8.10, 3 hosts)
 Template  : inventories/_template  (MySQL 8.4 defaults, group mysql_servers)
 Verified : 2026-12-18  (configure + initialize playbooks ran successfully)

 PURPOSE
 -------
 Copy this folder to inventories/<org>/<environment>/ to create a new
 inventory. This file lists everything that MUST be adjusted, everything that
 depends on the MySQL version, and the mistakes we already ran into.

 Do not edit the template in place for a real environment. Copy it first.

 QUICK START
 -----------
   cp -r inventories/_template inventories/<org>/<env>
   cd inventories/<org>/<env>
   1. hosts                 real host names + IPs (keep or rename the group)
   2. host_vars/            rename/add one file per host, set server_id
   3. group_vars/all.yml    search for CHANGE_ME (mycnf_template,
                            audit_log_filter_path, keyring_password)
   4. group_vars/<group>/<group>.yml   tunables (search for CHANGE_ME)
   5. create the encrypted vault.yml (see section 5); delete
      vault.yml.example afterwards
   6. validate (section 10), then run (section 7)
   grep -rn CHANGE_ME .     must print nothing before the first run.

 The template ships with the group name "mysql_servers", three example hosts
 (mysql-host-01..03) and MySQL 8.4 values. It has NO vault.yml on purpose.
 Compared with the 8.0.36 inventory only mycnf_template and
 audit_log_filter_path differ (section 3).


=============================================================================
 1. FOLDER LAYOUT
=============================================================================

   inventories/<org>/<environment>/
   |-- hosts                          group name, host names, IPs
   |-- group_vars/
   |   |-- all.yml                    fixed paths/names (same for every host)
   |   `-- <group name>/              folder name = group name in "hosts"
   |       |-- <group name>.yml       tunables (innodb_*, time zone, ...)
   |       |-- vault.yml              ENCRYPTED: MySQL login (see section 5)
   |       `-- vault.yml.example      plain-text example, ignored by Ansible
   `-- host_vars/
       `-- <host name>.yml            one file per host: server_id, report_host

 Do NOT put a "vars/" folder inside the inventory (the template has none). The enable_*/disable_*
 files (audit_log, pmm, thread_pool, keyring_plugin) live once at the repo
 root in vars/ and are used with:   -e @vars/<file>.yml


=============================================================================
 2. WHAT MUST BE CHANGED FOR EVERY NEW ENVIRONMENT  (checklist)
=============================================================================

 [ ] hosts
       - group name (e.g. [mysql_servers]) - used later in -e target=<group>
       - one line per host:   <host name><TAB>ansible_host=<IP>

 [ ] host_vars/<host name>.yml   (one per host)
       server_id:   unique number per host (1, 2, 3 ...)
       report_host: normally the host name
       !! The FILE NAME must match the host name in "hosts" EXACTLY,
          including upper/lower case. A different case = the file is NOT
          loaded and server_id/report_host are undefined for that host.

 [ ] group_vars/<group name>/<group name>.yml   (tunables, per server size)
       innodb_buffer_pool_size, innodb_buffer_pool_instances,
       innodb_io_capacity, innodb_io_capacity_max, innodb_log_buffer_size,
       innodb_redo_log_capacity, default_time_zone, large_pages,
       sql_generate_invisible_primary_key
       Note: innodb_buffer_pool_size should be a multiple of
       (innodb_buffer_pool_chunk_size x innodb_buffer_pool_instances),
       default chunk 128M. Example: 50G with 16 instances = 25 x 2G = OK.

 [ ] group_vars/<group name>/vault.yml   (encrypted, see section 5;
       create it from vault.yml.example, then delete the example)
       vault_mysql_user, vault_mysql_password

 [ ] group_vars/all.yml - review these:
       mycnf_template          which my.cnf template (see section 3)
       audit_log_filter_path   depends on MySQL version (see section 3)
       mysql_cnf_path          /etc/my.cnf  (default location mysqld reads;
                               a different path needs extra work on the host)
       mysql_base              /opt/mysql
       keyring_password        !! SEE SECTION 6 - do not reuse between envs
       os_packages             list of OS packages installed on the hosts


=============================================================================
 3. DEPENDS ON THE MYSQL VERSION
=============================================================================

                         MySQL 8.0.36                 MySQL 8.4
 mycnf_template          my.cnf-8.0.36.j2             my.cnf-8.4.j2
 audit_log_filter_path   /usr/share/mysql-8.0/        /usr/share/mysql-8.4/
                         audit_log_filter_linux_      audit_log_filter_linux_
                         install.sql                  install.sql

 ALWAYS confirm the audit script exists on a target host before running the
 initialize playbook:   ls <audit_log_filter_path>
 If the file is missing, the audit step of mysql_initialize_instance.yml fails.

 Note: my.cnf-8.0.36.j2 is currently identical to my.cnf-8.4.j2. The deploy
 task validates the file with "mysqld --validate-config" before writing it,
 so an option that does not exist in the installed version stops the deploy
 without touching the existing my.cnf.


=============================================================================
 4. TARGET HOST PREREQUISITES  (done on the servers, not by these playbooks)
=============================================================================

 [ ] OS: RedHat family, major version 7 or higher (RHEL 8/9 is fine).
 [ ] Login user "ansible" exists on every host and can log in over SSH
     (password with -k, or an SSH key).
 [ ] sudo for that user, file /etc/sudoers.d/ansible:
         ansible ALL=(ALL) NOPASSWD: ALL
     Check and permissions:
         sudo visudo -cf /etc/sudoers.d/ansible
         sudo chmod 0440 /etc/sudoers.d/ansible
     With NOPASSWD you do not need -K on the command line.
 [ ] MySQL server and client packages are already installed
     (the playbooks configure the OS; they do not install MySQL).
 [ ] mysqlsh (MySQL Shell) is installed - the initialize playbook uses it
     and it is NOT in os_packages.
 [ ] jemalloc is installed (it is listed in os_packages).
 [ ] Python is available on the hosts (needed by Ansible).


=============================================================================
 5. THE "VAULT" - WHAT IT IS (three different things!)
=============================================================================

 ansible user          Linux login Ansible uses to connect over SSH (-u ansible).
 MySQL user/password   vault_mysql_user + vault_mysql_password. A MySQL login
                       used by the playbooks to run SQL commands.
                       The initialize playbook CREATES root@'%' with
                       vault_mysql_password, so vault_mysql_user must be: root
 vault password        The password typed at "--ask-vault-pass". It only
                       unlocks the vault.yml file on the machine running
                       Ansible. It is NOT the MySQL password and never goes to
                       the servers.

 Create (opens an editor; press i, type, Esc, :wq - nothing is written
 until you save):
     ansible-vault create inventories/<org>/<env>/group_vars/<group>/vault.yml
 (vault.yml.example holds the content to type.)
 Content:
     vault_mysql_user: root
     vault_mysql_password: <password for MySQL root on the new servers>

 View / change:
     ansible-vault view inventories/<org>/<env>/group_vars/<group>/vault.yml
     ansible-vault edit inventories/<org>/<env>/group_vars/<group>/vault.yml

 IMPORTANT: once an encrypted vault.yml exists in group_vars, EVERY
 playbook run needs  --ask-vault-pass  (even the configure playbook, which
 does not use the MySQL login), because Ansible loads the whole folder.
 If it is missing you get: "Attempting to decrypt but no vault secrets found".

 Which playbooks actually use vault_mysql_user / vault_mysql_password:
     mysql_initialize_instance.yml
     tasks/keyring_component_verify_task.yml
     tasks/clone_plugin_verify_task.yml
     tasks/validate_passwd_component_verify_task.yml


=============================================================================
 6. SECURITY NOTES
=============================================================================

 - keyring_password (all.yml) is currently PLAIN TEXT in the repo. If this
   file is copied unchanged, all environments share one keyring password and
   it is readable on GitHub. Move it into vault.yml and use a DIFFERENT value
   per environment:   keyring_password: "{{ vault_keyring_password }}"
 - The keyring/TDE password cannot be recovered if it is lost - store it
   safely outside the repo as well.
 - Never commit plain-text MySQL passwords. Do not commit editor/backup
   files (.swp, .orig, .bak).
 - no_log: the tasks "Create root@'%' and grant privileges" and "Enable
   MySQL Shell history autosave" contain the password inside the command.
   With no_log: false it is printed on failure. Recommended on those two
   tasks:
       no_log: "{{ mysql_hide_secrets | default(true) | bool }}"
   (hidden by default; add -e mysql_hide_secrets=false to troubleshoot).
   A vault only protects the file, not the Ansible output.


=============================================================================
 7. RUN ORDER AND COMMANDS
=============================================================================

 Every playbook needs "-e target=<group or host name>".
   -e target=<group>        all hosts in the group
   -e target=<host name>    one host only
 Use  --limit <host>  to try a single host first.
 -k asks for the SSH password (drop it if you use SSH keys).
 --ask-vault-pass is needed as long as an encrypted vault.yml exists.

 Examples below use:  -i inventories/<org>/<env>/hosts

 0) Safe checks (change nothing)
      ansible-playbook -i <inv>/hosts playbooks/mysql_configure_rhel789.yml \
          -e target=<group> --syntax-check --ask-vault-pass
      ansible -i <inv>/hosts <group> -m ping -u ansible -k --ask-vault-pass
      ansible-playbook -i <inv>/hosts playbooks/mysql_configure_rhel789.yml \
          -e target=<group> -u ansible -k --ask-vault-pass --check --diff
    Notes: there is no --dry-run; the equivalent is --check. In check mode
    "command"/"shell" tasks are SKIPPED, so a --check of the initialize
    playbook does not simulate the MySQL steps. A --check can also fail on
    tasks that depend on earlier changes - that is not always a real error.

 1) Configure the OS  (user, directories, limits, THP, SELinux, my.cnf ...)
      ansible-playbook -i <inv>/hosts playbooks/mysql_configure_rhel789.yml \
          -e target=<group> -u ansible -k --ask-vault-pass
    It changes GRUB (transparent_hugepage=never) and disables SELinux:
    >>> REBOOT the hosts afterwards. <<<

 2) Initialize the instance (empty datadir, root user, plugins, time zones)
      ansible-playbook -i <inv>/hosts playbooks/mysql_initialize_instance.yml \
          -e target=<group> -u ansible -k --ask-vault-pass
    It stops by itself if mysqld is already running or the datadir is not
    empty (STEP 0 pre-flight).

 3) Later changes
      mysql_manage_params.yml   add/enable/disable/remove my.cnf parameters
                                  -e @vars/enable_thread_pool.yml  (etc.)
      mysql_deploy_mycnf.yml    re-deploy my.cnf (backs up the old one first)
      mysql_keyring_migration.yml  keyring plugin -> component

 Which configure playbook?
   mysql_configure_rhel789.yml   USE THIS (RHEL 7/8/9). Has all fixes
                                 (bash shell, home dir ownership, my.cnf).
   mysql_configure_rhel89.yml    older and frozen, do NOT use (planned for
                                 removal). It lacks the my.cnf deploy, the
                                 bash shell/home ownership fixes, and needs
                                 the community.general collection.


=============================================================================
 8. VARIABLE REFERENCE (what the playbooks expect to be defined)
=============================================================================

 group_vars/all.yml  (same for all hosts)
   mysql_cnf_path, mysql_cnf_backup_dir, mysql_section
   mycnf_template
   component_keyring_migration_cnf_template
   component_keyring_encrypted_file_cnf_template
   component_keyring_manifest_file_template
   audit_log_filter_path, mysql_zoneinfo_path
   mysql_port, mysql_user, mysql_group, mysql_home
   jemalloc_lib_rhel7, jemalloc_lib_rhel8
   keyring_old_data_path, keyring_migration_cnf
   keyring_password, keyring_manifest_path, keyring_component_path,
   keyring_path
   mysql_base, mysql_log_bin_dir, mysql_relay_log_dir,
   innodb_log_group_home_dir
   mysql_directories (list), os_packages (list)

 group_vars/<group>/<group>.yml  (tunables, asserted by the my.cnf deploy)
   innodb_buffer_pool_size, default_time_zone,
   sql_generate_invisible_primary_key, large_pages, innodb_io_capacity,
   innodb_io_capacity_max, innodb_buffer_pool_instances,
   innodb_log_buffer_size, innodb_redo_log_capacity

 host_vars/<host>.yml          server_id, report_host
 group_vars/<group>/vault.yml  vault_mysql_user, vault_mysql_password


=============================================================================
 9. MISTAKES WE ALREADY MADE (check these first when something fails)
=============================================================================

 1. Host name in "hosts" differs in upper/lower case from the file name in
    host_vars/ -> server_id/report_host undefined for that host.
 2. group_vars/<group>.yml (a FILE) and group_vars/<group>/ (a FOLDER) for
    the same group: the folder wins and the file is IGNORED, so the tunables
    become undefined. Use only the folder layout from section 1.
 3. Missing os_packages or mysql_port (copied from an older inventory such
    as hr/ppte, which lacks them).
 4. audit_log_filter_path copied from a different MySQL version
    (/usr/share/mysql-8.4 on an 8.0 server).
 5. No vault.yml for the new group (folder name must equal the group name)
    -> vault_mysql_user / vault_mysql_password undefined.
 6. Running without --ask-vault-pass while an encrypted vault.yml exists.
 7. Forgetting -e target=...  (all playbooks use: hosts: "{{ target }}").
 8. Passing several  -e @vars/enable_*.yml  files in one run: each one
    defines the list "mysql_params" and the LAST one replaces the others
    (extra-vars do not merge lists). Use one toggle file per run.
 9. mysql_deploy_mycnf.yml fails on a host that has no my.cnf yet (it backs
    up the existing file first). For the first deployment use the configure
    playbook.
10. The initialize playbook uses root with an EMPTY password until it has
    set the root password; after "DROP USER root@localhost" the account
    root@'%' with vault_mysql_password is used.
11. Cosmetic: a task name in mysql_initialize_instance.yml mentions
    mysql_zoneinfo_dir (not defined). The task still runs; only the displayed
    name shows an error text.
12. The ansible user "-u ansible" is NOT created by any playbook.


=============================================================================
 10. QUICK VALIDATION OF A NEW INVENTORY (before running anything)
=============================================================================

   ansible-inventory -i inventories/<org>/<env>/hosts --graph \
        --ask-vault-pass
   ansible-inventory -i inventories/<org>/<env>/hosts --host <host name> \
        --ask-vault-pass

 Check in the output of --host that these are NOT missing for every host:
   server_id, report_host, innodb_buffer_pool_size, mycnf_template,
   audit_log_filter_path, mysql_port, os_packages, vault_mysql_user,
   vault_mysql_password.
 The password is shown in clear text by --host: do not paste that output
 anywhere.

=============================================================================
 END
=============================================================================
