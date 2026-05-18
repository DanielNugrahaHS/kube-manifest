# Helm Install nodejs-healtcheck

- helm install nodejs-healthcheck ./nodejs -f ./nodejs values-healthcheck.yaml

# Helm Upgrade deployment nodejs-healtcheck

- helm upgrade nodejs-healthcheck ./nodejs -f ./nodejs values-healthcheck.yaml

# Helm Command
- helm list -A                -> list all helm app
- helm uninstall name_app     -> uninstall helm app