# Build nativo opcional do dashboard

`npm run build:native:dev` gera uma versão Native Federation em `dist/native-dashboard` para validação. O build padrão, o servidor local e o deploy existente continuam usando Webpack; o build nativo não é publicado automaticamente nem altera a configuração do shell.

A entrega integrada exige artefatos versionados, configuração do shell e validação autenticada antes da promoção dev → homologação → produção. A execução do build isolado não comprova esses critérios.
