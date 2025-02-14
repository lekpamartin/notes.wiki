# Automatique
Vous pouvez appliquer des valeurs fixes à vos tags dans le champs "Optional tag value". Nous vous recommandons de mettre des valeurs dynamiques. Par exemple en donnant comme valeur au tag le nom de l'application web: 
```bash
{WebApplication:Name}
```
Pour faire encore mieux, vous pouvez prélever une partie du champ avec une REGEX :  
```bash
{WebApplication:Name/([A-Za-z][0-9]++)}
```