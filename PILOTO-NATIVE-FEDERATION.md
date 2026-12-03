# Experimento Native Federation: NAO PUBLICAR

Esta branch prova o build do dashboard com Angular 22.3 e `@angular-architects/native-federation`, expondo `./App` e `./Routes`. Ela e usada em conjunto com a branch `experiment/native-federation-dashboard` do shell. O prototipo ainda nao cobre configuracoes por ambiente, pipeline, cache, rollback ou deploy e nao deve ser mesclado como esta.

Para o teste isolado, instalar com Node 24 e `npm ci --legacy-peer-deps`, executar `npx ng build --configuration development` e servir o diretorio `dist/vyracare-app-dashboard-mfe/browser` na porta 4301. O shell experimental inclui os testes de navegador e um servidor de arquivos local.
