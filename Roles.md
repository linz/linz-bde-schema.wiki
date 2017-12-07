See https://github.com/linz/linz-bde-schema/issues/62

There are currently 3 roles being defined:
# bde_user

cannot create databases nor roles, gets "bde" schema in search_path

# bde_admin

cannot create databases nor roles,  gets "bde" schema in search_path (same as bde_user)

# bde_dba

can create both databases and roles, gets "bde" and "bde_control" schemas in search_path
Used to be SUPERUSER as of `linz-bde-schema` version < 1.1.0
