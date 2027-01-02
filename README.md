<div align="center">

<img src="assets/banner-animado.svg" alt="Leandro Jessé — Builder de SaaS em produção" width="100%" />

# Construo SaaS que cobra. Do problema real à produção, com testes, cobrança e retenção.

**Desenvolvedor de produtos com IA · Sistemas de gestão para barbearias**

[Job & Comissões](https://www.jobecomissoes.com.br) · [LeiaNota](https://leianota.onrender.com) · [Portfólio](https://portfolio-vert-alpha-h2mwblh056.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/leandro-jesse-dev/)

</div>

---

## Sobre

Builder de SaaS em produção. Transformo operação real em sistema que cobra, retém e escala.

Criei o Job & Comissões a partir da rotina de uma barbearia real. Hoje ele está em produção, com cobrança recorrente via Asaas validada com pagamento real, arquitetura multi-tenant e 81 migrações aplicadas em produção com backup antes das mudanças de banco.

Trabalho dirigindo IA como ferramenta de engenharia: defino o produto, quebro a entrega em frentes pequenas, exijo testes verdes e valido em produção.

## Produtos

### Job & Comissões

**[www.jobecomissoes.com.br](https://www.jobecomissoes.com.br)** · [Repositório](https://github.com/leorecoa/Job-e-Comiss-es)

SaaS multi-tenant para barbearias que tira a operação do caderno e da conversa solta: o cliente agenda pelo link próprio da barbearia, a equipe trabalha sobre a mesma agenda e o dono fecha o mês sabendo exatamente quanto entrou, quanto é de cada profissional e quanto já foi pago.

- **Agendamento público em 4 passos** — link próprio por barbearia, editável pelo dono, com nome, logo, capa e cor da loja, proteção anti-robô e confirmação por e-mail com a identidade da barbearia.
- **Agenda, clientes e equipe** — serviços, horários, profissionais e acesso por convite, com papéis de dono, barbeiro e administrador.
- **Financeiro auditável** — comissões por profissional, vales com desconto automático, fechamento do mês com retrato gravado e pagamento separado, inclusive parcial. Fechamento pago não aparece como aguardando pagamento.
- **Retenção do cliente** — fidelidade por selos com cartão no Google Wallet no Android e link no iPhone, recado do dono no cartão salvo e avaliações do Google, sempre com a cara da barbearia dona.
- **Cobrança que funciona** — assinatura recorrente via Asaas, validada de ponta a ponta em produção com pagamento real via Pix, webhook idempotente e preço contratado preservado para quem já assina.
- **Isolamento por barbearia** — multi-tenancy com RLS no banco: cada barbearia enxerga somente os próprios dados.
- **Operação em produção** — domínio próprio, e-mail transacional, monitoramento de erros, SEO técnico e aplicativo Android em teste fechado na Play Store.

**Stack:** React 19 · TypeScript · Vite · Tailwind CSS · Supabase · Vercel · Asaas · Resend · Sentry · Vitest · Playwright · GitHub Actions

### LeiaNota

**[leianota.onrender.com](https://leianota.onrender.com)** · [Repositório](https://github.com/leorecoa/LeiaNota)

Documentos e contas a pagar para empresas sem digitação manual: upload, extração determinística, revisão humana antes de aprovar, proteção contra duplicidade, exportação e busca com a fonte citada — cada empresa isolada das demais.

### MostraLoja

[Repositório](https://github.com/leorecoa/Projeto-Site-Mansao-Maromba)

Vitrine digital em evolução para o dono apresentar produtos sem dificuldade, sobre uma base com catálogo, carrinho, checkout protegido, controle de estoque e administração por papéis, em identidade visual limpa e própria.

## Como entrego

- **Produto antes do código** — cada frente nasce de uma dor real da operação, não de lista de funcionalidades.
- **Auditoria antes da execução** — impacto, coerência e regressão são analisados antes de alterar qualquer tela ou regra.
- **Entregas pequenas e verificadas** — pull requests enxutos, merge somente com CI verde e conferência da main e da produção depois de cada publicação.
- **Coerência visual total** — mesmo padrão em todas as telas e superfícies vizinhas, sem regressão do que já foi aprovado.
- **Segurança operacional** — segredos fora do repositório, migrações com backup antes, documentação conferida contra a produção a cada entrega e cobrança real somente após validação ponta a ponta.

## Foco atual

- Converter o piloto do Job & Comissões em assinantes pagantes
- Validar o LeiaNota com piloto pago
- Construir produtos que sobrevivem sem mim: com teste, documentação e processo

## Contato

- **Job & Comissões:** [www.jobecomissoes.com.br](https://www.jobecomissoes.com.br)
- **LeiaNota:** [leianota.onrender.com](https://leianota.onrender.com)
- **LinkedIn:** [linkedin.com/in/leandro-jesse-dev](https://www.linkedin.com/in/leandro-jesse-dev/)
- **GitHub:** [github.com/leorecoa](https://github.com/leorecoa)
