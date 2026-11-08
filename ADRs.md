# ADRs

Índice gerado pelo pipeline a partir de `docs/adr/`. Não editar à mão — a decisão é escrita no arquivo de origem e esta página é refeita a cada sync.

| ADR | Decisão | Data | Status |
|---|---|---|---|
| [ADR-0002](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0002-hospedagem.md) | Hospedagem: AWS gerenciada no lugar da Railway | 26/08/2026 | aceita |
| [ADR-0004](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0004-jwt-stateless.md) | JWT stateless em vez de sessão em banco | 27/08/2026 | aceita |
| [ADR-0005](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0005-servico-de-email.md) | Brevo para o e-mail transacional | 31/08/2026 | aceita |
| [ADR-0011b](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0011b-transporte-do-jwt.md) | JWT em cookie `httpOnly` atrás do proxy do Next | 27/08/2026 | aceita |
| [ADR-0015](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0015-bibliotecas-de-auth.md) | `bcrypt` direto e PyJWT, sem camadas intermediárias | 27/08/2026 | aceita |
| [ADR-0017](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0017-subrede-publica.md) | Task Fargate em sub-rede pública, sem NAT Gateway | 26/08/2026 | aceita |
| [ADR-0018](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0018-rate-limit-em-memoria.md) | Rate limit com contador em memória, sem Redis | 05/09/2026 | aceita |
| [ADR-0019](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0019-imagem-como-precondicao-de-publicacao.md) | Imagem do look é pré-condição de publicação, não coluna obrigatória | 10/09/2026 | aceita |
| [ADR-0020](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0020-feed-publico-como-casa-da-plataforma.md) | Feed público é a casa da plataforma | 11/09/2026 | aceita |
| [ADR-0021](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0021-ocasiao-como-eixo-unico-de-categoria.md) | Ocasião é o eixo único de categoria do look | 11/09/2026 | aceita |
| [ADR-0022](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0022-clique-conta-sem-guardar-quem-clicou.md) | O clique conta sem guardar quem clicou | 17/09/2026 | aceita |
| [ADR-0023](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0023-favorito-fora-do-feed-publico.md) | O favorito vive fora do feed público | 17/09/2026 | aceita |
| [ADR-0024](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0024-perfil-publico-com-arroba.md) | O perfil público mora em `/@handle` | 22/09/2026 | aceita |
| [ADR-0025](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0025-foto-do-look-em-bucket-privado.md) | A foto do look vai para bucket privado, com endereço assinado | 24/09/2026 | aceita |
| [ADR-0026](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0026-estado-do-terraform-em-bucket-s3.md) | O estado do Terraform mora num bucket S3 com trava | 27/10/2026 | aceita |
| [ADR-0027](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0027-foto-da-peca-por-upload.md) | A foto da peça é enviada, e gerar com IA exige foto em todas | 06/11/2026 | aceita |
| [ADR-0028](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0028-geracao-pelo-vertex-ai.md) | A geração de imagem passa pelo Vertex AI | 06/11/2026 | aceita |
| [ADR-0029](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0029-monitoramento-com-prometheus-e-grafana-cloud.md) | Monitoramento: Prometheus ao lado da API, Grafana no Grafana Cloud | 06/11/2026 | aceita |
| [ADR-0030](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0030-deploy-pelo-pipeline.md) | O deploy sai do pipeline: o front pelo Vercel CLI, a API pelo ECS | 07/11/2026 | aceita; a autenticação na AWS foi substituída pelo ADR-0031 |
| [ADR-0031](https://github.com/kalebefukuda/veste-ai/blob/dev/docs/adr/0031-conta-nova-em-ohio-com-chave-de-deploy.md) | A AWS passa para uma conta nova em Ohio, e o pipeline entra por chave | 07/11/2026 | aceita |
