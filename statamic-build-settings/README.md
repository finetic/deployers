# Centrale Statamic-build

De buildactie gebruikt de centrale Dockerfile zodra het project
`docker/statamic-build.json` bevat. Een leeg object kiest de standaardbuild
met PHP 8.5 en Node 26. Zonder instellingen kiest de actie de lokale
`docker/prod/Dockerfile`. De projectmap is in beide gevallen de buildcontext
en levert onder meer de Caddy-configuratie en de applicatiecode.

De gedeelde PHP-instellingen staan in `frankenphp-runtime/statamic.ini` en
worden bij het bouwen van de Statamic-image geactiveerd. Gebruik
`docker/php.ini` in een project alleen voor afwijkingen, bijvoorbeeld
`memory_limit=1536M`. PHP leest dit bestand na de gedeelde instellingen.

## Projectinstellingen

- `PHP_RUNTIME_IMAGE` en `NODE_IMAGE` kiezen de PHP-runtime en Node-versie.
- `COMPOSER_GIT=1` installeert Git in de Composer-buildstage.
- Het productietarget is `prod`. LVO Weert levert `THEME` per site via de
  Bake-matrix. De frontendbuild wordt toegevoegd na de applicatielaag.
- `ENTRYPOINT_SOURCE=base` kiest het standaardentrypoint van de gedeelde
  runtime. Bestaande projectinstellingen met `prod-default-entrypoint` krijgen
  deze instelling automatisch.
- De build verwijdert de lokale configuratiecache en de Vite-devservermarker.
  Het entrypoint kan de configuratiecache bij het starten opbouwen.
- Waimo CMS gebruikt `APP_SOURCE=app_waimo` voor de geselecteerde applicatiecode
  en publieke opslagmappen. Met `ENTRYPOINT_SOURCE=project_entrypoint_no_healthcheck`
  schakelt Waimo de geërfde image-healthcheck uit. De workflow stelt het
  OCI-revisielabel in en de Compose-template in Puppet beheert de webhealthcheck.

## Uitrol

Merge Deployers eerst en publiceer vervolgens de PHP 8.4- en 8.5-runtimes
met GMP en de ImageMagick-CLI. Rol voor Waimo CMS eerst de Puppet-template
met de webhealthcheck uit. Valideer een standaardproject, LVO Weert en Waimo CMS op acceptatie
voordat je de overige projectwijzigingen uitrolt. De applicatiebuild ontvangt
Composer-auth als BuildKit-secret.

Zolang de lokale Dockerfile beschikbaar is, kun je de centrale build voor een
project terugdraaien door `docker/statamic-build.json` weg te halen en opnieuw te
bouwen. Afzonderlijk daarvan kun je bij een deployprobleem het vorige
applicatie-image opnieuw uitrollen.
