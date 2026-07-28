# list-tenant

## Objetivo

Playbook simples para listar os tenants aprovados (domínio admin) dos ambientes de desenvolvimento/homologação e de produção, via API do 3scale/API Manager.

## Como funciona

- `list.yml`: roda em `localhost`. Faz duas chamadas `curl` (uma por ambiente) contra a API `accounts.xml`, filtra o `admin_domain` de cada tenant aprovado e exibe a lista via `debug`.

## Uso

```bash
ansible-playbook list.yml
```

## Segurança

- **Achado crítico**: os `access_token` reais da API do API Manager (um por ambiente, dev/homologação e produção) estavam hardcoded em texto plano no playbook — convertidos em `{{ apiman_token_devhml }}`/`{{ apiman_token_prd }}`. **Recomenda-se fortemente rotacionar esses tokens**, já que estiveram expostos em texto plano.
- Os hostnames internos reais das APIs (`master.api.cpdh.orizon.com.br`, `master.api.cppr.orizon.com.br`) genericizados, consistente com o mapeamento já usado em outros projetos desta migração.
- `group_vars/all.yml` estava vazio — mantido como está.
