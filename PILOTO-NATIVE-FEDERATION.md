# Piloto de Native Federation do Dashboard

Esta branch prova o build do Dashboard com Angular 22.3 e `@angular-architects/native-federation`, expondo `./App` e `./Routes`. Use o shell experimental para os testes de navegação.

O workflow `pilot-dual-ci.yml` gera as entradas Webpack e Native Federation no mesmo artefato. O alvo isolado de dev usa `releases/dev/<commit>/<digest>/` para os arquivos e `pointers/dev/current.json` para a seleção. A primeira publicação gravou o pacote e promoveu o ponteiro no [run 49921914697](https://github.com/vyracare/vyracare-app-dashboard-mfe/actions/runs/49921914697).

Para ensaiar a reversão, confira o ETag corrente no S3, o commit publicado e o artefato ainda disponível no Actions. Configure `NF_RELEASE_PILOT_EXPECTED` com esse ETag e `NF_RELEASE_PILOT_OLD_RUN` e `NF_RELEASE_PILOT_OLD_COMMIT` com a origem do artefato anterior. O próximo push publica e promove a nova revisão usando o ETag esperado. A etapa de reversão usa o ETag da promoção para voltar à revisão anterior. Confira o ponteiro na CDN e a disponibilidade das duas revisões e retire as três variáveis específicas do ensaio ao concluir.

Para executar localmente, instale com Node 24 e `npm ci --legacy-peer-deps`. Execute `npx ng build --configuration development` e sirva `dist/vyracare-app-dashboard-mfe/browser` na porta 4301. O shell experimental inclui os testes de navegador e um servidor de arquivos local.
