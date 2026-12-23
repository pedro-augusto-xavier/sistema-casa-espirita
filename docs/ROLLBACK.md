# Rollback e homologação

## Rollback: voltar quando um deploy deu problema

1. **API (Render):** serviço → *Deploys* → escolhe o último deploy bom → *Rollback*.
   No plano free só ficam os dois deploys anteriores.
2. **Front (Vercel):** projeto → card de produção → *Instant Rollback*.
   No plano Hobby só volta para o deploy imediatamente anterior, e os próximos
   pushes deixam de ir para o ar sozinhos até desfazer o rollback (*Undo*).
3. **Banco:** na maioria dos casos, **não mexa**. A regra das migrations
   ([DEPLOY.md](../DEPLOY.md)) é não quebrar o código antigo.
   - `alembic downgrade` só depois de ler o `downgrade()` da migration: algumas
     cifram dados. Faça um backup antes ([BACKUP.md](BACKUP.md)).
   - Dado apagado ou estragado: o Neon free permite restaurar até **6 horas**
     atrás. Restaurar apaga o que foi gravado depois do ponto escolhido.
4. Confira `/health` e faça um login.
5. Corrija com `git revert` na `main` e aprove o deploy normalmente.

## Homologação: testar antes de ir para o ar (ainda não criada)

**Nunca copie o banco de produção para homologação**, nem como *branch* do Neon
a partir dele: são dados pessoais reais (ver [LGPD.md](LGPD.md)). Use um banco
vazio e pessoas inventadas.

1. Neon: um projeto novo, vazio.
2. Gerar chaves próprias (`python -m scripts.gerar_chaves` e uma `SECRET_KEY`).
3. Render: um segundo serviço apontando para o branch `homologacao`.
4. Vercel: variável `VITE_API_URL` do ambiente *Preview* apontando para esse serviço,
   e a URL do preview em `CORS_ORIGINS` do serviço de homologação.
5. Fluxo: push em `homologacao` → testar → merge na `main`.
